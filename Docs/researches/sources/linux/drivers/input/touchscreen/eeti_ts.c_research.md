# Research: sources/linux/drivers/input/touchscreen/eeti_ts.c

## Purpose

This file implements a simple I2C driver for EETI touch panels that emit six-byte motion packets. It reports single-touch position, optional pressure, and BTN_TOUCH while managing IRQ enablement through input open/close and suspend/resume.

## Important APIs/Data Structures

- `struct eeti_ts` holds the I2C client, input device, optional attention GPIO, touchscreen properties, mutex, and running flag.
- `eeti_ts_report_event()` decodes packet resolution bits, big-endian X/Y, optional pressure, and pressed state.
- `eeti_ts_read()` reads one six-byte packet and reports it if it is a motion packet.
- `eeti_ts_isr()` drains packets while an attention GPIO remains asserted.
- `eeti_ts_start()` and `eeti_ts_stop()` enable or disable the IRQ for input lifecycle.

## Control Flow

Probe allocates state/input, configures BTN_TOUCH, ABS_X/Y, ABS_PRESSURE, parses touchscreen properties, obtains optional `attn` GPIO, requests a threaded IRQ, immediately stops the device by disabling IRQ, and registers input. Opening starts the device under lock, sets `running`, enables IRQ, and performs a catch-up read if edge-triggered attention may have been missed. The ISR loops while running and attention is asserted, reading packets and reporting motion events. Close clears the running flag, uses a write barrier, and disables the IRQ. Suspend stops the device if input is enabled and may enable IRQ wake; resume reverses wake and restarts if needed.

## Dependencies

- I2C `i2c_master_recv()` packet reads.
- Optional GPIO descriptor named `attn`.
- Input touchscreen properties and single-touch reporting.
- OF compatible `eeti,exc3000-i2c` and I2C ID `eeti_ts`.

## Integration Points

- The attention GPIO is optional; without it the ISR reads once and relies on level-triggered IRQ behavior.
- Device presence is not actively probed; the driver trusts firmware description and waits for interrupts.
- Userspace receives a single-touch input device named from the I2C client.

## Risks

- Without attention GPIO, interrupt polarity/trigger configuration must be correct or packets can be missed.
- Stop does not lock, relying on the running flag and IRQ disable; the ISR observes the flag during its loop.
- Packet resolution bits drive shifts; malformed packets can distort coordinates.
- There is no controller reset or power control in this file.

## Test/Build Signals

- Build signal: `module_i2c_driver(eeti_ts_driver)` registers PM-aware I2C support.
- Probe signal: IRQ request succeeds, then IRQ is disabled until input open.
- Runtime signal: motion packets with bit 7 set should emit ABS_X/ABS_Y, optional ABS_PRESSURE, and BTN_TOUCH.
- PM signal: wake-capable devices should call `enable_irq_wake()`/`disable_irq_wake()`.
