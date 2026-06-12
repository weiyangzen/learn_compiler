# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8723be/table.c

## Purpose
This file provides RTL8723BE static hardware programming tables for PHY, power-group, RF radio path A, MAC, and AGC initialization. The arrays are vendor-derived register/value streams consumed by PHY configuration code.

## Important APIs/Data Structures
- `RTL8723BEPHY_REG_1TARRAY` and `RTL8723BEPHY_REG_1TARRAYLEN` contain baseband register/value pairs for 1T operation.
- `RTL8723BEPHY_REG_ARRAY_PG` and length provide power-group programming data.
- `RTL8723BE_RADIOA_1TARRAY` and length contain RF radio path A register/value data, including conditional markers embedded in the stream.
- `RTL8723BEMAC_1T_ARRAY` and length contain MAC register initialization values.
- `RTL8723BEAGCTAB_1TARRAY` and length contain AGC table writes, mostly targeting register `0xC78`.

## Control Flow
The file has no functions. Control flow occurs in table consumers that iterate each array according to its companion `ARRAY_SIZE` length and interpret entries as register/value pairs or conditional command markers. The arrays must therefore preserve exact ordering because later entries can override earlier hardware state.

## Dependencies
- Includes `<linux/kernel.h>` for `ARRAY_SIZE`.
- Exports symbols by normal global definitions declared in `table.h`.
- Consumers are expected to understand table formats, conditional markers, register width, and the 1T RTL8723BE hardware profile.

## Integration Points
- `rtl8723be/phy.c` and related configuration helpers use these tables through declarations in `table.h`.
- RF configuration in `rf.c` ultimately depends on the radio table through `rtl8723be_phy_config_rf_with_headerfile`.
- Hardware initialization depends on these values being applied before normal channel/RF operations.

## Risks
- The data is opaque and highly hardware-specific; a single incorrect value can degrade RF performance or prevent initialization.
- Conditional marker entries look like ordinary numeric data, so generic pair iteration must handle them exactly.
- Length variables are `u32` globals rather than compile-time constants, so consumers rely on correct object linkage.
- Tables are for 1T configuration; using them for a mismatched RF topology would be unsafe.

## Test/Build Signals
- Build signal: `table.h` declarations must match definitions and `ARRAY_SIZE` must compile.
- Runtime signal: PHY/MAC/RF table loaders complete successfully, BB/RF reads return expected values, and hardware can scan/associate.
- Regression signal: RF table errors often appear as failed channel switch, poor sensitivity, TX power anomalies, or AGC/RSSI instability.
