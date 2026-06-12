# Research: sources/linux/include/linux/mfd/samsung/core.h

## Purpose
This header defines the common Samsung S2M/S5M PMIC core structures, platform data, regulator metadata, and voltage-step constants.

## Important APIs and Data Structures
The dominant symbol family is `SEC_OPMODE` across 144 lines. Representative macros/constants: `MIN_3000_MV`, `MIN_2500_MV`, `MIN_2000_MV`, `MIN_1800_MV`, `MIN_1500_MV`, `MIN_1400_MV`, `MIN_1000_MV`, `MIN_900_MV`, `MIN_850_MV`, `MIN_800_MV`, `MIN_750_MV`, `MIN_650_MV`, `MIN_600_MV`, `MIN_500_MV`, `RAMP_DELAY_12_MVUS`, `STEP_50_MV`, and 3 more. Enums and enum-style groups: `sec_device_type`, `sec_opmode`. Representative enum values: `S5M8767X`, `S2DOS05`, `S2MPA01`, `S2MPG10`, `S2MPG11`, `S2MPS11X`, `S2MPS13X`, `S2MPS14X`, `S2MPS15X`, `S2MPU02`, `S2MPU05`, `SEC_OPMODE_OFF`, and 3 more. Defined structs: `sec_pmic_dev`, `sec_platform_data`, `sec_regulator_data`, `sec_opmode_data`.

## Control Flow
There is no executable control flow in this header; it is a declarative hardware contract. Runtime flow is driven by MFD/core and child drivers that include it, select enum IDs, then read, update, or mask the listed registers through their bus/regmap layer.

## Dependencies
The header has no direct include dependencies and relies on consumers or forward declarations for surrounding kernel types. It references kernel-facing types such as `gpio_desc`, `device`, `regmap`, `i2c_client`, `regulator_init_data`, `device_node`.

## Integration Points
Integration points include the MFD parent probe, regmap configuration, regulator descriptors, IRQ masking/status handling, power-management hooks, and board/firmware data that names supplies and child devices.

## Risks
The main risk is treating these constants as generic when they are tied to specific silicon register layouts and bit meanings.

## Test and Build Signals
Build and test signals include the header compiles for every enabled consumer; enum IDs remain in sync with driver tables; register masks are used with the expected regmap width and access permissions.
