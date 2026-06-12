# Research: sources/linux/drivers/media/pci/cx23885/netup-init.c

## Purpose
Programs the NetUP Dual DVB-S2 CI card's auxiliary clock through an AV-core I2C device so AUX_CLK runs at 27 MHz.

## Important APIs/data structures
- `netup_initialize(struct cx23885_dev *dev)` is the exported initializer.
- Local helpers `i2c_av_write`, `i2c_av_write4`, `i2c_av_read`, and `i2c_av_and_or` access 16-bit-addressed registers on I2C address `0x88 >> 1`.
- The initializer uses `dev->i2c_bus[2]` as the target bus.

## Control flow
The initializer obtains I2C bus 2 from the cx23885 device, clears bit `0x10` in register `0x803` to stop the microcontroller, writes AUX PLL fractional and integer values to registers `0x114` and `0x110`, then sets bit `0x10` in `0x803` to restart the microcontroller. The read-modify-write helper performs the stop/start bit updates.

## Dependencies
Depends on `cx23885.h`, `netup-init.h`, Linux I2C transfer support, and the parent device layout that provides `struct cx23885_i2c i2c_bus[]`.

## Integration points
Called from NetUP board bring-up before dependent tuner/CAM logic needs the programmed 27 MHz clock. It directly manipulates an AV/internal microcontroller device over the board I2C bus.

## Risks
I2C helper errors are logged but not returned to the caller, so initialization appears successful even if writes fail. Register values are magic constants without local validation. The code assumes bus index 2 and address `0x44` are correct for the board variant.

## Test/build signals
Build requires the cx23885 I2C bus definitions. Runtime signals are lack of `i2c write/read error` logs and hardware behavior consistent with a live 27 MHz AUX clock after initialization.
