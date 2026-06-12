# Research: sources/linux/drivers/input/touchscreen/zinitix.c

## Purpose
This file implements an I2C driver for Zinitix capacitive touch controllers such as BT4xx/BT5xx/AT100 variants. It manages regulator power sequencing, controller initialization, multitouch reporting, optional capacitive button reporting, and PM open/close behavior.

## Important APIs/Data Structures
- Register and status macros define command addresses, status bits, chip revisions, icon-event registers, and touch modes.
- `struct point_coord` and `struct touch_event` match the controller's reported touch data layout.
- `struct bt541_ts_data` stores I2C/input state, touchscreen properties, regulators, mode, keycodes, cached version info, and chip-specific icon status register.
- `zinitix_init_touch()` resets the controller, reads version/chip info, chooses icon status register, writes resolution/finger/button/mode settings, enables interrupts, and clears the queue.
- `zinitix_ts_irq_handler()` reads the touch event, handles optional icon key events, reports active fingers, clears interrupt status, and syncs input.

## Control Flow
Probe checks plain I2C support, allocates state, initializes regulators, requests a disabled threaded IRQ, parses optional `linux,keycodes`, registers the input device, and validates `zinitix,mode` as mode 2. Input open enables regulators, waits for chip power, sends vendor power-on sequence, initializes touch registers, and enables IRQ. Close disables IRQ and regulators. Suspend/resume stop or restart the device only when the input device is enabled.

## Dependencies
The driver depends on I2C, OF/property APIs, regulator bulk APIs, threaded IRQs, input multitouch, touchscreen property parsing, and optional keycode properties.

## Integration Points
It matches many `zinitix,*` OF compatibles, supports old regulator names through `vddo-supply` detection, and reports optional capacitive buttons from `linux,keycodes`. Standard touchscreen size properties are mandatory because initialization writes the controller's X/Y resolution from parsed properties.

## Risks
Only touch point mode 2 is supported; other `zinitix,mode` values fail probe. Version reads return `U8_MAX` on error but still set `have_versioninfo`, so broken communication may produce misleading cached values before later failures. Start error paths after regulator enable do not explicitly disable supplies before returning.

## Test/Build Signals
Build with Zinitix support, regulators, I2C, and input MT. Runtime signals include successful power-on sequence, version debug output, IRQ reporting for fingers and optional keys, mandatory touchscreen-size properties, and suspend/resume only toggling hardware while input is open.
