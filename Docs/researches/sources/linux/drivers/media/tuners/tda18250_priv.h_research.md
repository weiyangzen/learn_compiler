# Research: sources/linux/drivers/media/tuners/tda18250_priv.h

## Purpose
Defines the TDA18250 private register map, power/IRQ constants, and driver state structure used by `tda18250.c`.

## Important APIs/Data Structures
Register constants cover ID, power, IRQ, AGC, IF/RF, MSM, RSSI, crystal, PLL, and calibration registers from `R00_ID1` to `R5C_AGC_DEBUG`. `TDA18250_NUM_REGS` is 93. Power constants are `TDA18250_POWER_STANDBY` and `TDA18250_POWER_NORMAL`; IRQ masks are `TDA18250_IRQ_CAL`, `TDA18250_IRQ_HW_INIT`, and `TDA18250_IRQ_TUNE`. `struct tda18250_dev` stores frontend, I2C/regmap pointers, crystal selection, configured IFs in kHz, cached IF, master/slave and loop-through flags, warm flag, and an unused register shadow array.

## Control Flow
This header has no executable flow. Its constants are used to initialize regmap bounds, define volatile ranges, issue masked register writes, poll IRQs, and calculate PLL/tune sequences.

## Dependencies
Includes public `tda18250.h` for board configuration and common media/DVB types.

## Integration Points
Private to the TDA18250 driver. The C file relies on these symbolic offsets for every register transaction.

## Risks
Incorrect register offsets or IRQ masks break hardware bring-up and tune completion. The `i2c_mutex`, `i2c`, and `regs` fields are present in state but not materially used by the current implementation, which can confuse future maintenance.

## Test/Build Signals
Build verifies all register references. Runtime proof comes from recognized ID reads, successful hardware-init/calibration/tune IRQ waits, and correct standby/normal power transitions.
