# Research: sources/linux/tools/perf/arch/x86/util/mem-events.h

## Purpose
This header exposes the x86 memory event tables defined in `mem-events.c` to other x86 perf utility code.

## Important APIs/Data Structures
- Declares `perf_mem_events_intel` and `perf_mem_events_intel_aux`.
- Declares `perf_mem_events_amd` and `perf_mem_events_amd_ldlat`.
- Uses include guard `_X86_MEM_EVENTS_H`.

## Control Flow
The header has no runtime control flow. It provides extern declarations so PMU initialization can choose a table without owning the definitions.

## Dependencies
The declarations require `struct perf_mem_event` and `PERF_MEM_EVENTS__MAX` to be visible from the including translation unit. In this slice, `pmu.c` includes this header after the generic PMU/memory event support is available.

## Integration Points
The main integration point is `perf_pmu__arch_init()` in `pmu.c`, which assigns these arrays to `struct perf_pmu::mem_events` based on vendor and capabilities.

## Risks
The header does not include the generic memory-event header itself, so include order matters. Array dimensions must stay synchronized with `PERF_MEM_EVENTS__MAX` and the definitions in `mem-events.c`.

## Test/Build Signals
Successful compilation of `pmu.c` with this header validates include-order assumptions. Runtime memory event selection validates that the declared arrays are linked correctly.
