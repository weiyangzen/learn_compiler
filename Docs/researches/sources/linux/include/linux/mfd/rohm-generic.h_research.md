# Research: sources/linux/include/linux/mfd/rohm-generic.h

## Purpose
This header provides ROHM-wide MFD helper types, chip identifiers, DVS level constants, and regulator helper prototypes shared by several ROHM PMIC drivers.

## Important APIs and Data Structures
The dominant symbol family is `ROHM_CHIP` across 91 lines. Representative macros/constants: `ROHM_DVS_LEVEL_RUN`, `ROHM_DVS_LEVEL_IDLE`, `ROHM_DVS_LEVEL_SUSPEND`, `ROHM_DVS_LEVEL_LPSR`, `ROHM_DVS_LEVEL_SNVS`, `ROHM_DVS_LEVEL_VALID_AMOUNT`, `ROHM_DVS_LEVEL_UNKNOWN`. Enums and enum-style groups: `rohm_chip_type`. Representative enum values: `ROHM_CHIP_TYPE_BD9571`, `ROHM_CHIP_TYPE_BD9573`, `ROHM_CHIP_TYPE_BD9574`, `ROHM_CHIP_TYPE_BD9576`, `ROHM_CHIP_TYPE_BD71815`, `ROHM_CHIP_TYPE_BD71828`, `ROHM_CHIP_TYPE_BD71837`, `ROHM_CHIP_TYPE_BD71847`, `ROHM_CHIP_TYPE_BD72720`, `ROHM_CHIP_TYPE_BD96801`, `ROHM_CHIP_TYPE_BD96802`, `ROHM_CHIP_TYPE_BD96805`, and 1 more. Defined structs: `rohm_regmap_dev`, `rohm_dvs_config`.

## Control Flow
There is no executable control flow in this header; it is a declarative hardware contract. Runtime flow is driven by MFD/core and child drivers that include it, select enum IDs, then read, update, or mask the listed registers through their bus/regmap layer.

## Dependencies
Direct includes are `linux/regmap.h`, `linux/regulator/driver.h`. It references kernel-facing types such as `device`, `regmap`, `device_node`, `regulator_desc`, `regulator_dev`.

## Integration Points
Integration points include the MFD parent probe, regmap configuration, regulator descriptors, IRQ masking/status handling, power-management hooks, and board/firmware data that names supplies and child devices.

## Risks
The main risk is treating these constants as generic when they are tied to specific silicon register layouts and bit meanings.

## Test and Build Signals
Build and test signals include the header compiles for every enabled consumer; enum IDs remain in sync with driver tables; register masks are used with the expected regmap width and access permissions.
