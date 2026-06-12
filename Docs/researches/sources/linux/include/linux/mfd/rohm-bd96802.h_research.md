# Research: sources/linux/include/linux/mfd/rohm-bd96802.h

## Purpose
This header provides ROHM BD96802 regulator and interrupt identifiers for the MFD core and regulator/IRQ subdrivers.

## Important APIs and Data Structures
The dominant symbol family is `BD96802_BUCK1` across 74 lines. Representative macros/constants: none declared in this header. Enums and enum-style groups: `anonymous enum`. Representative enum values: `BD96802_OTP_ERR_STAT`, `BD96802_DBIST_ERR_STAT`, `BD96802_EEP_ERR_STAT`, `BD96802_ABIST_ERR_STAT`, `BD96802_PRSTB_ERR_STAT`, `BD96802_DRMOS1_ERR_STAT`, `BD96802_DRMOS2_ERR_STAT`, `BD96802_SLAVE_ERR_STAT`, `BD96802_VREF_ERR_STAT`, `BD96802_TSD_ERR_STAT`, `BD96802_UVLO_ERR_STAT`, `BD96802_OVLO_ERR_STAT`, and 29 more.

## Control Flow
There is no executable control flow in this header; it is a declarative hardware contract. Runtime flow is driven by MFD/core and child drivers that include it, select enum IDs, then read, update, or mask the listed registers through their bus/regmap layer.

## Dependencies
The header has no direct include dependencies and relies on consumers or forward declarations for surrounding kernel types. It integrates with ROHM common MFD/regulator helpers where chip IDs, regmap state, and DVS levels are shared.

## Integration Points
Integration points include the MFD parent probe, regmap configuration, regulator descriptors, IRQ masking/status handling, power-management hooks, and board/firmware data that names supplies and child devices.

## Risks
The main risk is treating these constants as generic when they are tied to specific silicon register layouts and bit meanings.

## Test and Build Signals
Build and test signals include the header compiles for every enabled consumer; enum IDs remain in sync with driver tables; register masks are used with the expected regmap width and access permissions.
