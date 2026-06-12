# Research: sources/linux/drivers/hid/wacom.h

## Purpose
`wacom.h` defines the system-facing Wacom driver state shared between Wacom HID parsing/report code and system integration code. It declares the main `struct wacom`, LED, battery, remote, and worker abstractions plus helper functions used to schedule work and normalize HID values.

## Important APIs/data structures
- Driver metadata defines version, author, description, and Wacom/Lenovo vendor ids.
- `enum wacom_worker` identifies deferred work targets: wireless, battery, remote, and mode-change.
- `struct wacom_led` wraps a `led_classdev`, LED trigger, owning `struct wacom`, group/id, brightness levels, and held state.
- `struct wacom_group_leds` groups status LEDs with a selected LED id and backing input/device ownership.
- `struct wacom_battery` stores power-supply registration state and battery status/capacity/connectivity fields.
- `struct wacom_remote` stores remote-control synchronization, FIFO, sysfs directory, and per-remote serial/input/battery/activity state for `WACOM_MAX_REMOTES`.
- `struct wacom` is the main per-HID-device object. It stores USB/HID pointers, embedded `struct wacom_wac`, mutex, work items, idle-prox timer, LED state, battery state, optional remote state, and a resources flag.
- Inline helpers include `wacom_schedule_work`, `wacom_s32tou`, and `wacom_rescale`.
- Function declarations expose report handling, capability setup, usage mapping/event/report hooks, battery work, LED helpers, device quirks, equivalent usage mapping, LED initialization, and idle-proximity timeout.

## Control flow
- The header has no independent runtime flow, but `wacom_schedule_work` dispatches from lower-level Wacom packet code to the correct `struct wacom` work item by container lookup from `struct wacom_wac`.
- `wacom_s32tou` undoes signed HID conversion for selected n-bit values, and `wacom_rescale` clamps/scales values for LED brightness or similar normalized outputs.

## Dependencies
- Includes kernel, module, HID, mod_devicetable, kfifo, LED, USB input, power-supply, timer, and unaligned access headers.
- Depends on Wacom-specific types and constants from `wacom_wac.h` through implementation files that include both headers.
- Function prototypes are implemented across Wacom source files, notably `wacom_sys.c` for system integration and `wacom_wac.c`/related files for packet parsing and input capabilities.

## Integration points
- `struct wacom` is allocated in `wacom_sys.c` probe and attached to `hid_device` driver data.
- `struct wacom_wac` is the bridge to packet parsing and capability setup; this header lets Wacom packet code schedule system work without owning USB/HID/sysfs details.
- LED and battery helpers integrate with Linux LED class and power_supply class.
- Remote support integrates input devices, kfifo work dispatch, sysfs directories, and per-remote battery devices.

## Risks
- Because `struct wacom` crosses multiple implementation files, field lifetime and locking assumptions must stay consistent. Work items can run after events from packet parsing, so teardown must cancel all work before resources disappear.
- `wacom_schedule_work` has no default case; adding enum values requires updating the switch.
- `wacom_s32tou` uses bit-width-sensitive conversion; invalid `n` values outside expected HID report sizes can produce surprising masks.
- LED group and remote arrays depend on Wacom constants and must stay synchronized with initialization logic in `wacom_sys.c`.

## Test/build signals
- Build coverage requires all Wacom implementation files to agree on this header's structures and prototypes.
- Runtime testing should exercise probe/remove, deferred wireless/battery/remote/mode-change work scheduling, LED class devices, power-supply registration, remote pairing state, and report parsing paths that call into the declared hooks.
- Static analysis should focus on workqueue lifetime, timer cancellation, lock coverage around LED/remote state, and value scaling edge cases.
