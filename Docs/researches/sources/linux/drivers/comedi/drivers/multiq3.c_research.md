# Research: sources/linux/drivers/comedi/drivers/multiq3.c

## Purpose
This file implements a legacy Comedi driver for the Quanser MultiQ-3 board. It exposes analog input, analog output, digital input, digital output, and an optional encoder/counter subdevice whose width depends on installed encoder chips.

## Important APIs/data structures
- Register and command macros describe the shared control register, AI/AO ports, and the encoder chip programming interface.
- `multiq3_set_ctrl()` centralizes writes to the control register and preserves required always-high `SH` and `CLK` bits.
- `multiq3_ai_insn_read()` and `multiq3_ao_insn_write()` implement synchronous AI/AO access.
- `multiq3_encoder_reset()` initializes an encoder channel into quadrature-x4 counting mode.
- `multiq3_encoder_insn_read()` latches and reads 24-bit encoder counts and recenters them around midscale for Comedi.

## Control flow
`multiq3_attach()` reserves a 16-byte I/O region, allocates five subdevices, and configures fixed AI/AO/DI/DO subdevices plus an encoder subdevice sized from `it->options[2] * 2`. It then caps encoder channels at eight and resets each available encoder.

AI reads first program the selected channel into the shared control register, wait for an end-of-conversion-ready bit, then for each sample pulse the conversion register, wait for the per-sample completion bit, and read a 13-bit two-byte sample which is converted from two’s complement to offset binary. AO writes assert the load and channel-select bits, write the DAC value, and then clear the control bits. Encoder reads select the encoder channel, reset the chip’s byte pointer, latch the counter into the output latch, read three bytes, and bias the value so hardware zero maps to the middle of the Comedi range.

## Dependencies
- Linux module support and core Comedi legacy APIs.
- Raw port I/O only; no PCI/MMIO abstraction is used.
- Optional encoder population is user-supplied configuration data rather than autodetected hardware state.

## Integration points
- Registered through `module_comedi_driver(multiq3_driver)`.
- Exposes `AI`, `AO`, `DI`, `DO`, and `COUNTER` subdevices.
- Uses Comedi readback allocation for AO state tracking.

## Risks
- The file header says IRQ is configured but not used.
- `multiq3_set_ctrl()` relies on preserving undocumented control-line invariants (`SH` and `CLK` always high), so unrelated edits there are risky.
- Encoder presence is configured by attach option rather than detected from hardware, so misconfiguration can expose nonexistent channels.
- Counter overflow is possible in principle; comments note the rollover distance but do not implement explicit overflow handling.

## Test/build signals
- Header status is `works`.
- The driver is a straightforward legacy module with manual configuration and no firmware dependency.
- No self-tests exist; the inline comments around encoder centering and control-register discipline are the main correctness guide.
