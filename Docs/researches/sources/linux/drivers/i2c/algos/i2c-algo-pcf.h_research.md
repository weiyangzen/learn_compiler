# Research: sources/linux/drivers/i2c/algos/i2c-algo-pcf.h

## Purpose
This local header defines PCF8584 control, status, clock, transfer-rate, and internal-register-selection constants used by `i2c-algo-pcf.c`.

## Important APIs/Data Structures
Important constants include control bits `I2C_PCF_PIN`, `I2C_PCF_ESO`, `I2C_PCF_ES1`, `I2C_PCF_ES2`, `I2C_PCF_STA`, `I2C_PCF_STO`, and `I2C_PCF_ACK`; compound commands `I2C_PCF_START`, `I2C_PCF_STOP`, `I2C_PCF_REPSTART`, and `I2C_PCF_IDLE`; status bits `I2C_PCF_LRB`, `I2C_PCF_LAB`, and `I2C_PCF_BB`; and clock/rate selector constants.

## Control Flow
The header has no executable flow. Its compound macros encode the command values used by the algorithm to start, stop, restart, idle, detect arbitration loss, check ACK, and access PCF8584 internal registers.

## Dependencies
It is protected by `I2C_PCF8584_H` and is included by the PCF algorithm implementation. It depends only on consumers interpreting these constants against PCF8584 register semantics.

## Integration Points
The implementation uses these definitions in `i2c_start()`, `i2c_stop()`, `i2c_repstart()`, `wait_for_pin()`, `wait_for_bb()`, and initialization register selection.

## Risks
Changing bit definitions changes hardware programming directly. The status aliases for `AD0` and `LRB` share the same bit, so context matters; careless renaming could obscure whether the algorithm is checking address or ACK state.

## Test/Build Signals
Build validation is through `CONFIG_I2C_ALGOPCF`. Runtime validation comes from PCF8584 initialization, correct bus-busy detection, ACK/NAK handling, and arbitration-loss handling in the algorithm using these constants.
