# Research: sources/linux/drivers/hid/i2c-hid/i2c-hid-core.c

## Purpose
This file implements the shared HID-over-I2C protocol core used by ACPI/OF/vendor wrapper drivers. It owns descriptor retrieval, report I/O, IRQ input handling, HID low-level callbacks, reset/power transitions, runtime integration with platform power hooks, and optional DRM panel-follower sequencing.

## Important APIs/Data Structures
- `struct i2c_hid_desc` models the HID-over-I2C descriptor fields: report descriptor register, input/output/data/command registers, vendor/product/version IDs, and maximum report sizes.
- `struct i2c_hid` is the core per-device state, including the I2C client, HID device, descriptor, buffers, command/reset locks, wait queue, quirk bits, `i2chid_ops`, and panel follower work state.
- Quirk bits such as `I2C_HID_QUIRK_NO_IRQ_AFTER_RESET`, `RESET_ON_RESUME`, `BAD_INPUT_SIZE`, `NO_SLEEP_ON_SUSPEND`, and `RE_POWER_ON` steer reset, suspend, and input validation behavior.
- Exported entry points are `i2c_hid_core_probe()`, `i2c_hid_core_remove()`, `i2c_hid_core_shutdown()`, and `i2c_hid_core_pm`.
- The HID LL driver callbacks are `i2c_hid_parse`, `start`, `stop`, `open`, `close`, `output_report`, and `raw_request`.

## Control Flow
Probe validates the IRQ, allocates `struct i2c_hid`, initializes locks/work/buffers, allocates a `hid_device`, and either powers/probes immediately or defers the initial probe when the device follows a DRM panel. The actual device probe checks the I2C address, reads or overrides the HID descriptor, validates version/length, fills HID identity fields, applies DMI and static quirks, requests a threaded IRQ, and registers the HID device.

Report parsing resets the device, optionally uses a DMI report descriptor override, otherwise reads the report descriptor register and calls `hid_parse_report()`. IRQ handling reads the input register with `i2c_master_recv()`, treats a zero-length report as reset completion, validates report length, handles known bogus-size cases, and forwards data through `hid_safe_input_report()` only while the HID device is open. Raw GET/SET requests serialize command traffic through `cmd_lock` and reset-sensitive output through `reset_lock`.

Suspend asks HID core to suspend, sends sleep unless quirked, disables IRQ, and powers down if wakeup is unavailable or forced. Resume powers up if needed, enables IRQ, optionally delays wakeup, resets or powers on depending on quirks, and calls HID reset-resume. Panel-follower devices queue power-on/resume work on panel prepare/enable and suspend/power down on panel unprepare/disable.

## Dependencies
- Linux I2C, HID, IRQ, PM, wakeirq, waitqueue, mutex, jiffies, unaligned access, and allocation APIs.
- DRM panel follower APIs for display-coupled touch devices.
- `i2c-hid.h` for wrapper-facing `i2chid_ops` and exported core declarations.
- `i2c-hid-dmi-quirks.c` helpers for descriptor/report/quirk overrides when `CONFIG_DMI` is enabled.
- HID vendor/product IDs from `../hid-ids.h`.

## Integration Points
- Platform wrapper drivers pass power sequencing callbacks and descriptor address into `i2c_hid_core_probe()`.
- HID core consumes the `hid_ll_driver` callbacks and receives input reports from the IRQ path.
- PM core uses exported `i2c_hid_core_pm`; wrapper drivers attach it to their `i2c_driver`.
- DRM panel infrastructure can delay registration and power transitions for touch devices tied to panel state.
- DMI quirks can replace descriptors or add HID initial quirks before HID registration.

## Risks
- Reset completion depends on IRQ behavior, wait queues, and device-specific quirks; missing a reset-complete interrupt can stall initialization unless the right quirk is present.
- Buffer sizing is adjusted after HID report parsing; IRQs are disabled during reallocation, so incorrect ordering could race input processing.
- Power sequencing spans wrapper callbacks, HID protocol `SET_POWER`, wakeup settings, and panel follower state; errors can leave hardware powered but unregistered or suspended but wake-capable.
- Input length repair for bad devices is intentionally narrow; applying it too broadly could pass malformed reports to HID core.
- Command formatting uses packed protocol fields and unaligned data-register writes, so descriptor field validation is critical.

## Test/Build Signals
- Builds as the core module code behind the I2C HID wrapper drivers and exports GPL symbols.
- Probe-time diagnostics check missing IRQs, descriptor version/length, I2C transfer failures, and HID registration failures.
- Runtime signals include reset timeout warnings, incomplete report errors, bad returned report IDs, and power transition failures.
- Suspend/resume behavior is covered by PM callbacks in `i2c_hid_core_pm`; panel-follower behavior depends on DRM panel callback exercise.
