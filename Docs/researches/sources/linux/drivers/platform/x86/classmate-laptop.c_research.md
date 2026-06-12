# Research: sources/linux/drivers/platform/x86/classmate-laptop.c

## Purpose

`classmate-laptop.c` provides ACPI support for Intel Classmate PC devices. It registers separate ACPI drivers for accelerometers, tablet mode, backlight/rfkill, and extra keys, exposing firmware events through input devices, backlight class devices, rfkill devices, and sysfs attributes.

## Important APIs and Data Structures

- `struct cmpc_accel` stores accelerometer sensitivity, V4 g-select range, and V4 open/closed state for suspend/resume.
- `cmpc_add_acpi_notify_device()` and `cmpc_remove_acpi_notify_device()` are shared helpers for ACPI devices that expose input events.
- ACPI HIDs identify feature blocks: `ACCE0000`, `ACCE0001`, `TBLT0000`, `IPML200`, and `FNBT0000`.
- V4 accelerometer helpers call `ACMD` with four integer arguments; pre-V4 helpers call `ACMD` with two integer arguments.
- Tablet mode uses `TCMD`; backlight and WLAN rfkill use `GRDI`/`GWRI` with device IDs `0xC0` and `0xC1`.
- `struct ipml200_dev` groups the backlight device and WLAN rfkill device created for the IPML200 ACPI node.
- `cmpc_keys_codes` maps low bits of ACPI key events to input key codes.

## Control Flow

Module init registers five ACPI drivers in order: keys, IPML/backlight/rfkill, tablet, pre-V4 accelerometer, and V4 accelerometer. If any registration fails, already registered drivers are unregistered in reverse order. Module exit unregisters all five.

The shared input helper allocates an input device, assigns the ACPI device as parent, runs a feature-specific initializer, registers the input device, and stores it as driver data on the ACPI device.

The V4 accelerometer driver allocates state, sets default sensitivity and g-select through ACPI, creates `sensitivity` and `g_select` sysfs files, registers an input device with signed ABS_X/Y/Z axes, and stores accelerometer state on the input device. Opening the input device programs sensitivity/g-select and starts the accelerometer; closing stops it. ACPI notify event `0x81` reads three 16-bit axis values and reports them. PM suspend stops the sensor only when it was open; resume restores settings and restarts it.

The pre-V4 accelerometer driver follows the same shape but lacks g-select and PM state tracking. It reports unsigned 0-255 ABS_X/Y/Z values and starts/stops around input open/close.

The tablet driver registers an input switch device, reads initial state through `TCMD`, reports `SW_TABLET_MODE`, updates on notify `0x81`, and refreshes state on resume.

The IPML200 driver registers a platform backlight device named `cmpc_bl` with max brightness 7 and an rfkill device named `cmpc_rfkill`. Backlight get/set call `GRDI`/`GWRI` with `0xC0`. Rfkill query/set call `GRDI`/`GWRI` with `0xC1`, mapping firmware bit 0 to blocked/unblocked state.

The keys driver creates an input device with all keys in `cmpc_keys_codes`; notify events use the low nibble as an index and bit `0x10` as release indication.

## Dependencies

The driver depends on ACPI bus drivers and notifications, input, backlight, rfkill, sysfs device attributes, PM sleep helpers, slab allocation, and firmware methods named `ACMD`, `TCMD`, `GRDI`, and `GWRI`.

## Integration Points

- ACPI device IDs publish module matching for all supported Classmate feature nodes.
- Input integration exposes accelerometer ABS axes, tablet-mode switch state, and extra function keys.
- Backlight integration exposes a platform backlight class device.
- Rfkill integration exposes WLAN software block control.
- Sysfs integration exposes accelerometer `sensitivity` and V4 `g_select` attributes.

## Risks

- Several ACPI buffer-return paths assume successful firmware returns a buffer of expected size and type; malformed firmware output could lead to invalid reads.
- The pre-V4 accelerometer `sensitivity` store does not validate range, while V4 restricts values to 1-127.
- Allocated `struct cmpc_accel` state is not freed in the normal remove paths after input unregistration, based on the source as written.
- Rfkill allocation treats non-NULL returns as registerable, but `rfkill_alloc()` can return error pointers; this area needs careful build/runtime validation against current rfkill API expectations.
- The source snapshot contains duplicated or malformed lines in `cmpc_accel_sensitivity_store_v4()`, `cmpc_get_accel()`, and `cmpc_set_rfkill_wlan()` as written, which are strong compile-failure signals.

## Test and Build Signals

- Build coverage needs ACPI, input, backlight, rfkill, PM sleep, and sysfs support.
- Compile checks are especially important for the malformed duplicated lines visible in this snapshot and for obsolete helper usage such as `kmalloc_obj`.
- Runtime validation on Classmate hardware should cover all ACPI nodes independently: V4 and pre-V4 accelerometer open/close and notify reporting, sensitivity/g-select sysfs, tablet-mode state and resume refresh, backlight brightness get/set, WLAN rfkill query/set, and function-key press/release events.
- Diagnostic signals include ACPI method failures, input registration failures, backlight registration failures, rfkill registration errors, and missing ACPI HIDs.
