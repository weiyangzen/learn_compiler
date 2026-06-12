# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192ee/table.h

## Purpose
This header declares the RTL8192EE initialization tables exported by `table.c` and publishes the expected element counts for each table. It is the contract between chip-specific data and the PHY/MAC/RF initialization code that consumes it.

## Important APIs and Data Structures
- `RTL8192EE_PHY_REG_ARRAY_LEN`, `RTL8192EE_PHY_REG_ARRAY[]`: baseband PHY register table.
- `RTL8192EE_PHY_REG_ARRAY_PG_LEN`, `RTL8192EE_PHY_REG_ARRAY_PG[]`: power-group register table.
- `RTL8192EE_RADIOA_ARRAY_LEN`, `RTL8192EE_RADIOA_ARRAY[]`: RF path A table.
- `RTL8192EE_RADIOB_ARRAY_LEN`, `RTL8192EE_RADIOB_ARRAY[]`: RF path B table.
- `RTL8192EE_MAC_ARRAY_LEN`, `RTL8192EE_MAC_ARRAY[]`: MAC register table.
- `RTL8192EE_AGC_TAB_ARRAY_LEN`, `RTL8192EE_AGC_TAB_ARRAY[]`: AGC table.

## Control Flow
The header has no runtime control flow. Its include guard prevents duplicate inclusion, and consumers use the length macros to bound loops over the extern arrays.

## Dependencies
It includes `<linux/types.h>` for `u32`. The concrete definitions live in `table.c`, and hardware/PHY code depends on this header for symbol declarations.

## Integration Points
The header integrates the table data with RTL8192EE initialization routines. It is also included by `sw.c`, making the chip table symbols part of the driver's registered HAL configuration surface even though the actual use occurs in lower PHY/HW code.

## Risks
The length constants are manually maintained. If they drift from actual array sizes, consumers may miss entries or read past the table. There is no type distinction between different table formats, so consumers must know the correct stride and marker semantics for each array.

## Test and Build Signals
Build verifies that consumers can include the header and that `table.c` provides the extern symbols. Runtime confidence comes from successful hardware initialization. Static validation should count actual array elements and compare them to the length macros whenever table data changes.
