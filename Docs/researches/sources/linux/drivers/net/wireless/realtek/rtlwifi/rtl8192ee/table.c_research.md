# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192ee/table.c

## Purpose
This file is a data table provider for RTL8192EE hardware initialization. It contains register/value arrays for baseband PHY setup, per-rate power gain programming, RF path A/B setup, MAC setup, and AGC setup. The code is intentionally declarative; the actual interpreter is in the PHY/HW initialization code outside this file.

## Important APIs and Data Structures
- `RTL8192EE_PHY_REG_ARRAY[]` stores baseband register/value pairs for the default PHY configuration.
- `RTL8192EE_PHY_REG_ARRAY_PG[]` stores power-group programming entries, using tuples that include path/group selectors, register address, bitmask, and value.
- `RTL8192EE_RADIOA_ARRAY[]` and `RTL8192EE_RADIOB_ARRAY[]` store RF register/value pairs for each radio path.
- `RTL8192EE_MAC_ARRAY[]` stores byte-oriented MAC register initialization values.
- `RTL8192EE_AGC_TAB_ARRAY[]` stores AGC table writes, largely targeting repeated gain-table register programming.

## Control Flow
There is no executable control flow in this file. During hardware/PHY initialization, other driver code iterates over the arrays in fixed strides, interprets conditional marker entries such as `0xFF010718`, `0xCDCDCDCD`, and associated sentinel values, and writes the resulting values to BB, RF, MAC, or AGC registers.

## Dependencies
The file includes only `table.h`, which provides `u32` declarations and length constants. Consumers depend on the arrays having lengths matching `RTL8192EE_*_LEN` macros in `table.h` and on the data layout matching the consumer loop stride.

## Integration Points
The arrays integrate with the 8192EE PHY configuration path via `table.h` extern declarations. The data also indirectly affects `sw.c` hardware initialization because `rtl8192ee_hal_ops.hw_init` eventually relies on chip tables to bring MAC/BB/RF blocks into the expected state.

## Risks
Because these are raw register tables, a single value or stride mismatch can cause silent hardware misconfiguration. Conditional marker entries must be interpreted consistently by the consumer; if marker semantics change, table data can be applied to the wrong hardware variant. The file has no compile-time validation that the declared lengths match actual element counts.

## Test and Build Signals
Build succeeds if every array declared in `table.h` is defined once here. Runtime signals are successful MAC/BB/RF initialization, stable channel operation, expected transmit power, and absence of PHY/RF programming errors during hardware bring-up. A useful static check is comparing actual array element counts against the `RTL8192EE_*_LEN` macros.
