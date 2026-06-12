# Research: sources/linux/arch/powerpc/perf/power10-events-list.h

## Purpose
This header is the canonical event-code list for the POWER10 PMU in this subset. It enumerates generic core, branch, cache, TLB, alternate, and memory-access event encodings through repeated `EVENT(name, code)` macro invocations.

## Important APIs/data structures
- The file is a pure macro list; the `EVENT()` macro is defined by includers such as `power10-pmu.c` to generate enums, sysfs attributes, or pointers.
- Key generic events include `PM_CYC`, `PM_INST_CMPL`, `PM_BR_CMPL`, `PM_BR_FIN`, `PM_LD_REF_L1`, `PM_LD_MISS_L1`, `PM_DTLB_MISS`, and `PM_ITLB_MISS`.
- Alternate encodings like `PM_CYC_ALT` and `PM_INST_CMPL_ALT` support fallback scheduling.
- `MEM_LOADS` and `MEM_STORES` encode marked instruction completion with threshold/sample bits suitable for memory profiling.

## Control flow
- No runtime control flow exists here. Control flow is compile-time: includers redefine `EVENT()` to materialize enums, sysfs event attributes, or arrays, then include this file.

## Dependencies
- Depends on the includer supplying a compatible `EVENT()` macro.
- Consumed by `power10-pmu.c`.

## Integration points
- Supplies the raw event codes used by `power10-pmu.c` for generic-event mappings, cache-event tables, sysfs `events/` exports, and alternative-event selection.
- The memory access encodings align with the format fields and validation logic defined in `isa207-common.h` and `power10-pmu.c`.

## Risks
- Because the header is macro-driven and untyped on its own, mistakes in an event code propagate to every generated surface simultaneously.
- Several comments document semantic meaning, but there is no local validation that the encodings match Power10’s raw-event ABI.

## Test/build signals
- Build signal is successful inclusion by `power10-pmu.c` under multiple `EVENT()` definitions.
- Runtime signals are indirect: correct sysfs event names and correct generic/cache perf event mappings rely on these constants.
