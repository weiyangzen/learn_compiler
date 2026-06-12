# Research: sources/linux/include/linux/regulator/mt6363-regulator.h

## Purpose
This header defines MT6363 regulator register addresses, bit positions, masks, and related constants for buck, LDO, SRAM, FCCM, watchdog/debug, and ISINK control.

## Important APIs/Data Structures
The file is macro-heavy and includes constants such as `MT6363_TOP_TRAP`, `MT6363_TOP_TMA_KEY_L`, buck enable/low-power/voltage selector addresses and masks, protected buck key/debug addresses, LDO enable/low-power/op-enable/hardware-low-power addresses, vocal/vosel masks, FCCM controls, and ISINK control masks. It includes `linux/bits.h` for `GENMASK()`.

## Control Flow
There are no functions. Provider code uses these macros to build regulator descriptors and regmap operations for selector, enable, low-power, mode, and debug registers.

## Dependencies
The header depends on `linux/bits.h` for bit mask generation. Actual I/O is performed elsewhere through regmap and regulator helper functions.

## Integration Points
It integrates MT6363 silicon register definitions with the regulator provider driver, regmap, and regulator core descriptor fields.

## Risks
Because this file encodes hardware addresses and masks, any wrong value can program the wrong rail or control bit. Protected/debug registers require exact key and address handling in the driver.

## Test/Build Signals
Build signals include MT6363 driver compilation and `GENMASK()` availability. Runtime signals include successful regmap access, correct enable/vsel behavior for bucks and LDOs, FCCM mode control, and ISINK register handling.
