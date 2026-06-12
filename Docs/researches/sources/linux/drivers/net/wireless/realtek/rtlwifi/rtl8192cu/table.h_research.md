# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/table.h

## Purpose
This header declares the RTL8192CU static hardware-parameter tables and their lengths. It is the table contract between `table.c` and the hardware/PHY/RF configuration code.

## Important APIs/Data Structures
Length macros include `RTL8192CUPHY_REG_2TARRAY_LENGTH`, `RTL8192CUPHY_REG_1TARRAY_LENGTH`, `RTL8192CUPHY_REG_ARRAY_PGLENGTH`, `RTL8192CURADIOA_2TARRAYLENGTH`, `RTL8192CURADIOB_2TARRAYLENGTH`, `RTL8192CURADIOA_1TARRAYLENGTH`, `RTL8192CURADIOB_1TARRAYLENGTH`, `RTL8192CUMAC_2T_ARRAYLENGTH`, `RTL8192CUAGCTAB_2TARRAYLENGTH`, `RTL8192CUAGCTAB_1TARRAYLENGTH`, and high-power variants. The header declares corresponding `u32` arrays.

## Control Flow
No code executes here. Consumers use the length macros to iterate arrays from `table.c` with fixed strides appropriate to each table class.

## Dependencies
The header includes `<linux/types.h>` for `u32`. It depends on the array definitions in `table.c` matching every declared length.

## Integration Points
`hw.c` uses these declarations when populating `rtlphy->hwparam_tables`. `phy.c` later reads those pointers to program MAC, BB, AGC, RF, and power-group settings.

## Risks
Length mismatches can cause skipped configuration entries or out-of-bounds reads. Table names distinguish 1T, 2T, and high-power variants; selecting the wrong table can break RF behavior.

## Test/Build Signals
Compilation verifies declarations and definitions agree on symbol names. Runtime hardware initialization and traffic on normal/high-power, 1T/2T devices validate the table selection and lengths.
