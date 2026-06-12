# Research: sources/linux/drivers/input/serio/ams_delta_serio.c

## Purpose
Implements the Amstrad Delta (E3) keyboard/mailboard serio port. It bridges a GPIO/FIQ-collected PS/2-like bitstream from a circular buffer into the standard serio/AT keyboard stack.

## Important APIs/Data Structures
`struct ams_delta_serio` stores the serio port, keyboard regulator, and FIQ buffer pointer. `check_data()` validates stop bit and odd parity. `ams_delta_serio_interrupt()` drains the FIQ circular buffer and forwards scancodes.

## Control Flow
Probe (`ams_delta_serio_init`) allocates private data, obtains the FIQ buffer from platform data, gets the `vcc` regulator, requests the IRQ, allocates and registers a `SERIO_8042` port, and stores driver data. Open enables keyboard power through the regulator; close disables it. The IRQ handler clears the pending flag, drains all buffered words, validates framing/parity, extracts the data byte, and calls `serio_interrupt()`. Remove unregisters the serio port.

## Dependencies
Depends on platform data definitions from `ams-delta-fiq.h`, platform devices, regulators, IRQ handling, and serio. It is selected by `CONFIG_SERIO_AMS_DELTA` and depends on `MACH_AMS_DELTA` in Kconfig.

## Integration Points
The driver feeds standard AT keyboard handling through a `SERIO_8042` port. Board/FIQ code outside this file owns the timing-sensitive sampling and circular buffer population.

## Risks
Correctness depends on platform data pointing to a valid shared FIQ buffer with expected indexes. Regulator lookup converts `-ENODEV` to `-EPROBE_DEFER`, so probe timing depends on board regulator setup. Non-standard mailboard scancodes require userspace keymap handling, as noted in comments/Kconfig help.

## Test/Build Signals
Build signals include `module_platform_driver(ams_delta_serio_driver)` and Kconfig/Makefile mapping to `ams_delta_serio.o`. Runtime tests should cover regulator enable/disable, malformed parity/stop-bit warnings, circular-buffer wraparound, and delivery of scancodes to `atkbd`.
