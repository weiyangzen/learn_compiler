# Research: sources/linux/include/linux/perf/arm_pmuv3.h

## Purpose
Defines ARMv8 PMUv3 event numbers, register bit masks, filter bits, and helper switch macros used by ARM PMU implementations.

## Important APIs/Data Structures
Constants define counter indexes (`ARMV8_PMU_CYCLE_IDX`, `ARMV8_PMU_INSTR_IDX`), architectural event IDs, SPE/AMU/trace/MTE/implementation-defined event IDs, PMCR bits and masks, overflow status masks, event type masks, EL filter bits, user-access bits, and PMMIR field masks. `PMEVN_CASE()` and `PMEVN_SWITCH()` generate compile-time switch cases for numbered event counters before including architecture-specific `asm/arm_pmuv3.h`.

## Control Flow
There is no runtime function body except macro-expanded switch flow. PMU code maps perf events to constants, programs PMUv3 registers using masks, handles overflow bits, and uses `PMEVN_SWITCH()` to select per-counter register accesses.

## Dependencies
Relies on generic bit macros such as `BIT`, `BIT_ULL`, `GENMASK`, and architecture register access definitions from `asm/arm_pmuv3.h`.

## Integration Points
Used by ARM/arm64 PMUv3 drivers, KVM PMU mapping, and perf event-to-hardware encoding tables.

## Risks
Event IDs and register masks are architecture ABI definitions; incorrect constants silently count the wrong hardware event. `PMEVN_SWITCH()` warns on invalid counter indexes and only handles general counters 0-30, with cycle/instruction counters handled separately.

## Test/Build Signals
Build coverage must include the architecture header. Runtime tests should validate event mappings, overflow handling, EL exclusion filters, user-access controls, and counter selection across supported PMUv3 versions.
