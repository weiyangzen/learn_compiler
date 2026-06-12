# Research: sources/linux/arch/arc/include/asm/perf_event.h

## Purpose
Declares the ARC architecture interface built around `arc_reg_pct_build`, `arc_reg_cc_build`, `ARC_PERF_MAX_COUNTERS`, and `ARC_REG_CC_BUILD`.

## Important APIs/Data Structures
- Data structures such as `struct arc_reg_pct_build` and `struct arc_reg_cc_build`: describe hardware state or architecture-owned metadata layouts.
- Macros/constants such as `ARC_PERF_MAX_COUNTERS`, `ARC_REG_CC_BUILD`, `ARC_REG_CC_INDEX`, `ARC_REG_CC_NAME0`, `ARC_REG_CC_NAME1`, and `ARC_REG_PCT_BUILD`: compile-time contract exported by this header.

## Control Flow
This header is controlled primarily at compile time. Preprocessor conditionals such as `CONFIG_USER`, `CONFIG_KERN`, `CONFIG_CPU_BIG_ENDIAN`, and `CONFIG_PERF_EVENTS` select which macros, structures, or helper declarations become visible to the including translation unit.

## Dependencies
- Configuration coupling: `CONFIG_USER`, `CONFIG_KERN`, `CONFIG_CPU_BIG_ENDIAN`, and `CONFIG_PERF_EVENTS`.

## Integration Points
This header integrates by defining the compile-time contract used by includers through `struct arc_reg_pct_build`, `struct arc_reg_cc_build`, `ARC_PERF_MAX_COUNTERS`, `ARC_REG_CC_BUILD`, and `ARC_REG_CC_INDEX`.

## Risks
- Header mistakes propagate widely because macros, inline helpers, or structure layouts are compiled into many translation units at once.
- Heavy compile-time branching increases the risk of rarely built configuration combinations drifting out of sync.

## Test/Build Signals
- Compile-time variability is visible through `CONFIG_USER`, `CONFIG_KERN`, `CONFIG_CPU_BIG_ENDIAN`, and `CONFIG_PERF_EVENTS`.
- No dedicated self-test lives in this file; practical validation comes from architecture builds, boot coverage, and the subsystem paths that exercise the exported interfaces.
