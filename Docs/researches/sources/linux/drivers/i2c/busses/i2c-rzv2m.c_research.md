# Research: sources/linux/drivers/i2c/busses/i2c-rzv2m.c

## Purpose
This file implements the Renesas RZ/V2M I2C adapter. It performs byte-oriented transfers using a transaction-complete interrupt and explicit START/STOP trigger registers.

## Important APIs/Data Structures
`struct rzv2m_i2c_priv` stores the MMIO base, adapter, clock, selected bus mode, completion, and calculated low/high timing registers. `struct bitrate_config` defines mode-specific low-period percentage and maximum hold-time constraints. `rzv2m_i2c_algo` exposes `.xfer` and functionality. `rzv2m_i2c_quirks` rejects zero-length messages.

## Control Flow
Probe maps registers, gets the clock and shared reset, deasserts reset, requests the transaction-complete IRQ, initializes adapter fields, calculates timing, enables runtime PM, initializes hardware, and registers a numbered adapter. `rzv2m_i2c_xfer()` resumes the device, rejects a busy bus, then sends each message with STOP only on the final message. `rzv2m_i2c_xfer_msg()` triggers START, sends 7-bit or 10-bit address bytes, sends or receives message payload bytes, and conditionally emits STOP. Byte read/write helpers reinitialize the completion, wait for IRQ completion, and validate ACK behavior.

## Dependencies
The driver uses the platform bus, I2C core, MMIO accessors, interrupt completions, runtime PM, clock APIs, reset control, firmware timing parsing, and polling helpers.

## Integration Points
Device tree binds through `"renesas,rzv2m-i2c"`. The adapter is registered through `i2c_add_numbered_adapter()`, supports raw I2C, SMBus emulation except quick, and 10-bit addressing. System sleep callbacks disable/enable the controller and recalculate timing on resume.

## Risks
Only 100 kHz and 400 kHz firmware bus speeds are accepted. The shared reset is only deasserted because other hardware may be affected. Read of the final byte requires careful ACK disable, 9th-clock timing selection, and wait-state release. Any timeout or non-NACK error reinitializes the controller, while NACK forces STOP. Repeated-start behavior is limited to suppressing STOP between message calls.

## Test/Build Signals
Build registration is through `module_platform_driver(rzv2m_i2c_driver)` and `MODULE_DEVICE_TABLE(of, rzv2m_i2c_ids)`. Tests should cover 100 kHz and 400 kHz timing, invalid speed rejection, 7-bit and 10-bit addressing, multi-message STOP suppression, final-byte read ACK handling, busy-bus `-EAGAIN`, NACK `-ENXIO`, timeout recovery, and suspend/resume.
