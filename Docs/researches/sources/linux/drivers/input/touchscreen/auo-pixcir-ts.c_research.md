# Research: sources/linux/drivers/input/touchscreen/auo-pixcir-ts.c

## Purpose
`auo-pixcir-ts.c` drives AUO in-cell touchscreens using a Pixcir-style I2C register protocol. It reports up to two contacts, single-touch compatibility events, touch area/orientation, and handles device-side interrupt and power modes.

## Important APIs/Data Structures
`struct auo_pixcir_ts` stores the I2C client, input device, interrupt and reset GPIOs, physical path, maximum geometry, touch-indicate mode state, wait queue, and stop flag. `struct auo_point_t` holds decoded coordinate, area major/minor, and orientation for each reported contact. Register macros define coordinate, touch area, interrupt, power, version, calibration, raw data, and EEPROM locations.

The driver uses SMBus block and byte accessors, input MT type-A reporting (`input_mt_sync()`), GPIO descriptors, wait queues, threaded IRQs, and input open/close callbacks.

## Control Flow
Probe allocates state/input, reads required `x-size` and `y-size`, sets single-touch and multitouch ABS ranges, obtains indexed interrupt and reset GPIOs, deasserts reset, reads firmware version, configures touch-indicate interrupt mode, requests the threaded IRQ, stops the device into deep sleep, registers input, and stores client data. Opening starts active mode, clears `stopped`, enables IRQ, and enables device interrupts; closing disables device interrupts, disables host IRQ, wakes the IRQ loop, and enters deep sleep.

The threaded IRQ loops while active. In touch-indicate mode it checks the interrupt GPIO for release, otherwise it reads coordinate and touch-area blocks, rejects out-of-range coordinates, reports each nonzero point, emits BTN_TOUCH and ABS_X/ABS_Y for the first contact, syncs, and waits briefly before polling again. Suspend/resume either preserves wakeup behavior in sleep mode or stops/starts the device according to input open state.

## Dependencies
The file depends on I2C/SMBus support, input core, GPIO descriptors, wait queues, IRQ support, OF/device properties, and a valid IRQ line plus two GPIOs.

## Integration Points
The I2C ID is `"auo_pixcir_ts"` and OF compatible is `"auo,auo_pixcir_ts"`. Firmware/device properties must provide `x-size` and `y-size`. The reset and interrupt GPIOs are requested by index rather than named bindings. The input device reports `AUO-Pixcir touchscreen`.

## Risks
The IRQ thread can loop until `stopped` or release detection, so the wait queue and memory barriers are important for close/suspend. Type-A multitouch reporting is older and may require userspace compatibility expectations. Required geometry properties use `x-size`/`y-size` rather than common touchscreen property names. GPIO indexing can be fragile if firmware binding order is wrong.

## Test/Build Signals
Build with I2C, GPIO, input, and OF support. Runtime tests should confirm reset GPIO sequencing, firmware version read, interrupt configuration, deep-sleep stop on probe, open/close start-stop behavior, two-contact reporting with area/orientation, release handling in touch-indicate mode, and wakeup-source suspend/resume paths.
