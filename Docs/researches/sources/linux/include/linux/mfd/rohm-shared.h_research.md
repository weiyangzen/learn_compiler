# Research: sources/linux/include/linux/mfd/rohm-shared.h

## Purpose
This small shared header centralizes ROHM RTC and alarm bit masks that are reused by PMIC RTC implementations.

## Important APIs and Data Structures
The dominant symbol family is `BD70528_MASK` across 21 lines. Representative macros/constants: `BD70528_MASK_RTC_SEC`, `BD70528_MASK_RTC_MINUTE`, `BD70528_MASK_RTC_HOUR_24H`, `BD70528_MASK_RTC_HOUR_PM`, `BD70528_MASK_RTC_HOUR`, `BD70528_MASK_RTC_DAY`, `BD70528_MASK_RTC_WEEK`, `BD70528_MASK_RTC_MONTH`, `BD70528_MASK_RTC_YEAR`, `BD70528_MASK_ALM_EN`. Enums and enum-style groups: none declared in this header.

## Control Flow
There is no executable control flow in this header; it is a declarative hardware contract. Runtime flow is driven by MFD/core and child drivers that include it, select enum IDs, then read, update, or mask the listed registers through their bus/regmap layer.

## Dependencies
The header has no direct include dependencies and relies on consumers or forward declarations for surrounding kernel types. It integrates with ROHM common MFD/regulator helpers where chip IDs, regmap state, and DVS levels are shared.

## Integration Points
Integration points are PMIC RTC drivers, alarm IRQ setup, BCD/time conversion, 12/24-hour mode handling, and wake-capable alarm status paths.

## Risks
The main risk is treating these constants as generic when they are tied to specific silicon register layouts and bit meanings.

## Test and Build Signals
Build and test signals include the header compiles for every enabled consumer; enum IDs remain in sync with driver tables; register masks are used with the expected regmap width and access permissions.
