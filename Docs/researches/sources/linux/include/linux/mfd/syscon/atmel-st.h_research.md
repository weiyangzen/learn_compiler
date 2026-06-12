# Research: sources/linux/include/linux/mfd/syscon/atmel-st.h

## Purpose
This header defines Atmel system timer syscon register offsets and watchdog/periodic/real-time status bits.

## Important APIs and Data Structures
The dominant symbol family is `AT91_ST` across 45 lines. Representative macros/constants: `AT91_ST_CR`, `AT91_ST_WDRST`, `AT91_ST_PIMR`, `AT91_ST_PIV`, `AT91_ST_WDMR`, `AT91_ST_WDV`, `AT91_ST_RSTEN`, `AT91_ST_EXTEN`, `AT91_ST_RTMR`, `AT91_ST_RTPRES`, `AT91_ST_SR`, `AT91_ST_PITS`, `AT91_ST_WDOVF`, `AT91_ST_RTTINC`, `AT91_ST_ALMS`, `AT91_ST_IER`, and 6 more. Enums and enum-style groups: none declared in this header.

## Control Flow
There is no executable control flow in this header; it is a declarative hardware contract. Runtime flow is driven by MFD/core and child drivers that include it, select enum IDs, then read, update, or mask the listed registers through their bus/regmap layer.

## Dependencies
Direct includes are `linux/bitops.h`. The constants are meant for syscon/regmap users that already obtained a system-controller regmap.

## Integration Points
Integration points include device-tree compatible and phandle lookups, platform drivers that request syscon regmaps, and subsystem code that updates shared SoC control registers.

## Risks
The main risk is treating these constants as generic when they are tied to specific silicon register layouts and bit meanings. Syscon registers are often shared across subsystems, so read-modify-write users must preserve unrelated bits and coordinate ownership.

## Test and Build Signals
Build and test signals include the header compiles for every enabled consumer; enum IDs remain in sync with driver tables; register masks are used with the expected regmap width and access permissions; device-tree compatible/phandle lookups resolve to the intended regmap.
