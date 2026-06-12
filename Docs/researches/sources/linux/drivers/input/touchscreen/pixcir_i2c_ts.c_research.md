# Research: sources/linux/drivers/input/touchscreen/pixcir_i2c_ts.c

## Purpose

This file implements an I2C multitouch driver for Pixcir touchscreen controllers, including older two-finger devices and TangoC devices with hardware tracking IDs. It manages GPIO-controlled reset/enable/wake lines, interrupt mode, power mode, and MT slot reporting.

## Important APIs/Data Structures

- `struct pixcir_i2c_chip_data` describes maximum finger count and whether hardware IDs are present.
- `struct pixcir_i2c_ts_data` stores the I2C client, input device, ATTB/reset/enable/wake GPIOs, chip data, touchscreen properties, and running flag.
- `struct pixcir_report_data` contains parsed positions and optional IDs.
- `pixcir_ts_parse()` reads the controller report and converts raw little-endian coordinates through touchscreen properties.
- `pixcir_ts_report()` assigns or looks up MT slots and emits positions.
- `pixcir_set_power_mode()`, `pixcir_set_int_mode()`, and `pixcir_int_enable()` configure controller registers.

## Control Flow

Probe resolves chip data from OF or I2C ID, allocates input, parses touchscreen properties and validates size, initializes MT slots, gets required ATTB and optional reset/wake/enable GPIOs, requests a falling-edge threaded IRQ, resets the controller, sets idle power mode, stops the device, registers input, and stores client data.

Input open optionally asserts enable, configures level-touch active-low interrupt mode, sets `running`, and enables controller interrupt generation. The IRQ handler loops while `running`, reading and reporting touch data, then checks ATTB; when ATTB deasserts it emits a final empty frame if needed and exits. Input close disables interrupt generation, clears `running`, synchronizes IRQ, and deasserts enable.

Suspend/resume either starts/stops the device for wakeup use or stops/starts it around system sleep depending on `device_may_wakeup()` and whether the input device is open.

## Dependencies

The driver depends on I2C, GPIO descriptors, threaded IRQs, input-mt, touchscreen property helpers, unaligned little-endian helpers, OF/I2C match data, and power-management helpers.

## Integration Points

It binds through I2C IDs `pixcir_ts` and `pixcir_tangoc` or OF compatibles `pixcir,pixcir_ts` and `pixcir,pixcir_tangoc`. Board firmware must provide `attb` GPIO and touchscreen size properties; reset, wake, and enable GPIOs are optional. Userspace sees a direct multitouch input device.

## Risks

The threaded IRQ can loop with `msleep(20)` while ATTB remains asserted, so the `running` flag and `synchronize_irq()` are important on stop. Devices without hardware IDs rely on software slot assignment, while TangoC uses key-based slot lookup and may drop contacts if no free slot exists. Interrupt and power-mode register writes can fail during start/stop and leave state partially changed. Wakeup suspend behavior starts the device even when input is closed.

## Test/Build Signals

Build requires I2C, GPIO, OF, and input-mt support. Runtime tests should validate ATTB GPIO behavior, reset timing, start/stop register writes, both hardware-ID and software-assigned slot modes, final empty frame emission on release, and wakeup suspend/resume paths.
