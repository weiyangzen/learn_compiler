# Research: sources/linux/include/linux/mfd/syscon/clps711x.h

## Purpose
This header defines Cirrus Logic CLPS711x syscon register offsets and bit fields for keyboard, timers, LCD, serial, DRAM, GPIO wake, and clock control.

## Important APIs and Data Structures
The dominant symbol family is `SYSCON1_KBDSCAN` across 90 lines. Representative macros/constants: `SYSCON_OFFSET`, `SYSFLG_OFFSET`, `SYSCON1_KBDSCAN`, `SYSCON1_KBDSCAN_MASK`, `SYSCON1_TC1M`, `SYSCON1_TC1S`, `SYSCON1_TC2M`, `SYSCON1_TC2S`, `SYSCON1_BZTOG`, `SYSCON1_BZMOD`, `SYSCON1_DBGEN`, `SYSCON1_LCDEN`, `SYSCON1_CDENTX`, `SYSCON1_CDENRX`, `SYSCON1_SIREN`, `SYSCON1_ADCKSEL`, and 55 more. Enums and enum-style groups: none declared in this header.

## Control Flow
There is no executable control flow in this header; it is a declarative hardware contract. Runtime flow is driven by MFD/core and child drivers that include it, select enum IDs, then read, update, or mask the listed registers through their bus/regmap layer.

## Dependencies
The header has no direct include dependencies and relies on consumers or forward declarations for surrounding kernel types. The constants are meant for syscon/regmap users that already obtained a system-controller regmap.

## Integration Points
Integration points include device-tree compatible and phandle lookups, platform drivers that request syscon regmaps, and subsystem code that updates shared SoC control registers.

## Risks
The main risk is treating these constants as generic when they are tied to specific silicon register layouts and bit meanings. Syscon registers are often shared across subsystems, so read-modify-write users must preserve unrelated bits and coordinate ownership.

## Test and Build Signals
Build and test signals include the header compiles for every enabled consumer; enum IDs remain in sync with driver tables; register masks are used with the expected regmap width and access permissions; device-tree compatible/phandle lookups resolve to the intended regmap.
