# Switch shortcuts (RC1 prototype)

This feature is based on `v3.0.0-rc1` (commit
`d6bffc89e7f06b006e324425fa147aa82889d214`). It adds the **Shortcut**
function on color LCD radios. Existing SYS, MDL and TELE shortcuts are unchanged.

## Configuration

1. Open Model Settings / Special Functions and create a function.
2. Select a physical, customizable or logical switch and choose **Shortcut**.
3. Select a menu destination or an **Apps** entry and enable the function.

For the V12's SW1–SW6, choose **Toggle** in the customizable-switch configuration
if the shortcut should activate on every press. **2POS** retains a latched state:
one press activates, the next deactivates. Grouping and startup positions retain
their existing meaning. Nothing is assigned automatically.

Radio Settings / Global Functions offers the same action, with the existing
restriction that customizable switches and logical switches are model-only
triggers. A model can still disable Global Functions.

**Set Main Screen** remains a separate existing function for selecting a widget
screen. A Shortcut destination under Screen Settings opens the screen's editor;
Model / Telemetry opens telemetry configuration.

## Activation

- A trigger must first be observed inactive after startup, a model change or
  enabling the function. It runs once when it subsequently becomes active.
- Shortcuts operate only on the main screen. Activations during settings pages,
  dialogs, widget selection, fullscreen widgets, key lock or an active standalone
  tool are consumed. They do not execute later when that UI closes.
- Held triggers do not repeat. Standard logical switches can provide timing or
  more complex conditions.
- Triggers are sampled by the UI task, like Set Main Screen. Very short pulses
  can be missed while the UI is busy; this prototype does not add a mixer-side
  event queue.
- Global Functions are evaluated before model functions, then in slot order.
  Once an action opens a menu/tool, further actions in that pass are blocked by
  the changed UI state.
- Flight Reset and Add Screen are excluded from this navigation selector.

## Lua tools

Tools use the existing `/SCRIPTS/TOOLS/` catalog and native standalone runner,
including supported folders containing `main.lua` or `main.luac`. Assignments
store the catalog's display label, as existing key shortcuts do. Use unique
labels; renaming a tool's label requires selecting it again. Labels are limited
to 249 UTF-8 bytes by the existing YAML custom-reader interface.

A missing tool produces a brief notification, without repeated retries while
the trigger remains active. An already-running tool is not replaced.

The native runner pauses Lua mixer/function scripts and widget refresh while a
tool is open. The C++ mixer continues. This behavior is inherited from manually
launching tools and must be considered for models using Lua mixer scripts.

## Storage and compatibility

The packed firmware function record remains 11 bytes. The destination occupies
its existing numeric parameter; tool names are allocated separately only for
configured tools. Name storage follows copy/paste, insertion, deletion, clearing,
model loading and radio reset. The clipboard retains its own name across model
changes.

YAML uses `func: SHORTCUT` and a quoted `def` scalar:

```yaml
func: SHORTCUT
def: "TOOLS_CHAN_MON,1"
```

For a tool the scalar is `APP,<display label>,<enabled>`. YAML escaping is applied
to the whole scalar, and the final comma separates the enabled flag, so commas
inside labels survive a round trip. Malformed shortcut parameters disable the
assignment. Generated tables and existing function IDs are preserved apart from
the debug-only final Test function moving after the new entry.

Existing RC1 models/settings load normally. Use the matching modified Companion
for editing these assignments. Older firmware and Companion versions do not
understand `SHORTCUT`; preserve a backup of settings/models before using the
prototype or rolling back.

## Hardware validation checklist

Hardware testing has not been performed by the developer of this patch.

- Back up the SD card's radio settings and models; confirm the firmware target is
  the V12 and the startup version identifies this prototype.
- Verify calibration, model selection, switches, mixer/channel output and RF
  operation remain correct on a bench setup.
- Confirm existing SYS/MDL/TELE short and long presses.
- Assign SW1 to a tool and SW5 to Channel Monitor. Test momentary and latched
  configurations, long holds, rapid presses and grouped switches.
- Boot with a trigger active and change models with it active: no action until
  it becomes inactive and is activated again.
- Activate from a settings page, confirmation dialog, key lock and fullscreen
  widget; close that UI while still holding it: no deferred action.
- Launch ExpressLRS, Finder and Betaflight tools individually; verify input,
  module communication, long-RTN exit and restoration of the main view.
- Try another shortcut while a tool runs. Verify the current tool stays active.
- Remove/rename a configured tool and check the notification and lack of retries.
- Save/reboot and exercise SF/GF copy/paste, insert, delete, clear and disable.
- Round-trip through the matching Companion and verify destinations remain
  associated with the right slots.
- Check the existing Set Main Screen function against the GPSQR widget screen.
- Observe mixer/RF behavior while opening and closing tools, including models
  using Lua mixer/function scripts.

## Build

Use the EdgeTX development container with RC1's pinned submodules. Configure a
release build with `PCB=V12`, `NATIVE_BUILD=OFF`, `EdgeTX_SUPERBUILD=OFF`, and
`cmake/toolchain/arm-none-eabi.cmake`, then build target `firmware`. The V12 target
produces `firmware.uf2`. This prototype enables `TEST_BUILD_WARNING` and identifies
itself as `v3.0.0-rc1-shortcuts` via `EDGETX_VERSION_TAG`.

Native radio tests use target `gtests-radio`; the SDL simulator uses `simu`.
Companion tests use `gtests-companion`, and the application uses `companion`.
