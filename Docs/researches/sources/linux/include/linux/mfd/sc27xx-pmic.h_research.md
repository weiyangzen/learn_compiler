# Research: sources/linux/include/linux/mfd/sc27xx-pmic.h

## Purpose
This header exposes the Spreadtrum SC27xx PMIC charger-type detection API used by USB and power-supply integration.

## Important APIs and Data Structures
The dominant symbol family is `SC27XX_PMIC_H` across 7 lines. Representative macros/constants: none declared in this header. Enums and enum-style groups: none declared in this header. Referenced shared structs: `device`. Callable interfaces or inline helpers: `sprd_pmic_detect_charger_type`.

## Control Flow
Consumers include the header, initialize any shared objects such as none declared in this header, then call exported helpers such as `sprd_pmic_detect_charger_type` around regmap or bus operations. The constants determine which register offsets, masks, and enum IDs are used for each runtime path.

## Dependencies
The header has no direct include dependencies and relies on consumers or forward declarations for surrounding kernel types. It references kernel-facing types such as `device`.

## Integration Points
Integration points are the MFD parent, regmap or bus access layer, child device descriptors, interrupt routing, and platform/firmware data.

## Risks
The main risk is treating these constants as generic when they are tied to specific silicon register layouts and bit meanings.

## Test and Build Signals
Build and test signals include the header compiles for every enabled consumer; enum IDs remain in sync with driver tables; register masks are used with the expected regmap width and access permissions; call sites build against helper prototypes such as `sprd_pmic_detect_charger_type`.
