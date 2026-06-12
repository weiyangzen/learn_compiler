# Research: sources/linux/drivers/input/touchscreen/hynitron_cstxxx.c

## Purpose
`hynitron_cstxxx.c` is an I2C multitouch driver for Hynitron CST3xx/CST340-style controllers. It includes bootloader entry, firmware identity checking, input setup, and a vendor-derived touch packet parser.

## Important APIs/Data Structures
`struct hynitron_ts_chip_data` defines per-chip maximum touch count, check code, and callbacks for firmware info, bootloader entry, input init, and touch reporting. `struct hynitron_ts_data` stores chip data, client, input device, touchscreen properties, and reset GPIO. Main functions include `hyn_probe()`, `hyn_interrupt_handler()`, `cst3xx_firmware_info()`, `cst3xx_bootloader_enter()`, and `cst3xx_touch_report()`.

## Control Flow
Probe allocates state, gets match data, obtains required reset GPIO, resets, enters bootloader mode, initializes input, validates firmware/check code, and requests IRQ. IRQ dispatches through the chip’s `report_touch()` callback. The CST3xx parser reads a 28-byte touch buffer, validates check bytes, sends a stop/read-complete command, parses touch count, finger ID, switch state, coordinates, and width, reports active contacts, then syncs slots.

## Dependencies
The driver uses I2C master send/transfer, reset GPIO, input multitouch, touchscreen property parsing, OF match data, unaligned helpers, and threaded IRQs.

## Integration Points
The OF compatible `hynitron,cst340` maps to `cst3xx_data`. The I2C device ID is `hynitron_ts`. Touchscreen property parsing can override defaults; otherwise it falls back to 1152x1920.

## Risks
The source states that many register values are undocumented and guessed from vendor behavior. Bootloader entry uses retry/reset timing. Touch buffer sizing assumes five fingers. Firmware missing or check-code mismatch aborts probe. The sanity check compares `max_touch_num < finger_id`, so boundary interpretation must match firmware IDs.

## Test/Build Signals
`module_i2c_driver()`, I2C/OF tables, and async probe preference are build signals. Runtime logs identify bootloader-entry failure, firmware mismatch/missing firmware, touch-read failures, IRQ request failure, and invalid coordinate defaults.
