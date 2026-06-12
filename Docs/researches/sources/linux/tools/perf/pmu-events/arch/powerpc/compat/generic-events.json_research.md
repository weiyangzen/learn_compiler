# Research: sources/linux/tools/perf/pmu-events/arch/powerpc/compat/generic-events.json

## Purpose
This file defines 23 generic PowerPC compatibility PMU event aliases. It provides a cross-generation baseline for cycles, completed instructions, floating-point completion, TLB/cache misses, load/store completion, dispatch, branches, run cycles, and memory-source events.

## Important APIs/data structures
Each object uses `EventName`, `EventCode`, and `BriefDescription`. Key aliases include `PM_CYC`, `PM_CYC_INST_CMPL`, `PM_FLOP_CMPL`, `PM_L1_ITLB_MISS`, `PM_NO_INST_AVAIL`, `PM_LD_CMPL`, `PM_ST_CMPL`, `PM_INST_DISP`, `PM_RUN_CYC`, `PM_L1_DTLB_RELOAD`, `PM_BR_TAKEN_CMPL`, `PM_L1_ICACHE_MISS`, `PM_DATA_FROM_L3MISS`, `PM_BR_MPRED_CMPL`, and `PM_INST_CMPL`.

## Control flow
Perf's PowerPC pmu-events generation loads this compatibility file separately from model-specific directories. At runtime, these aliases provide stable names for scripts or metrics that should work across multiple PowerPC PMU generations when the underlying event encoding is compatible.

## Dependencies
The file depends on PowerPC perf map logic that includes compatibility aliases and on hardware support for the listed event codes. It also depends on the event names remaining compatible with model-specific PowerPC files such as Power8, Power9, and Power10.

## Integration points
The table integrates with PowerPC model directories by offering generic aliases that overlap with more detailed model-specific event files. It is a compatibility layer for users and metrics that do not need every processor-generation-specific event variant.

## Risks
Compatibility aliases can mask differences between processor generations if a name is available but semantics vary subtly. Duplicate names with model-specific files must be handled correctly by perf's map and alias resolution logic.

## Test/build signals
Signals include JSON parsing, generated compatibility table compilation, and no duplicate-alias errors when combined with model-specific PowerPC data. Runtime signals include `perf list` and `perf stat -e PM_CYC,PM_INST_CMPL` on supported PowerPC systems.
