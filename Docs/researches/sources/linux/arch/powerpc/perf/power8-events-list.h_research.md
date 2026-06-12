# Research: sources/linux/arch/powerpc/perf/power8-events-list.h

## Purpose
This header lists POWER8 raw event encodings used by the POWER8 PMU implementation outside the provided subset. In this subset it still matters as a source artifact because it encodes the generic/cache/memory event vocabulary expected for POWER8-era perf support.

## Important APIs/data structures
- The header is a sequence of `EVENT(name, code)` macro expansions.
- It includes generic events such as `PM_CYC`, `PM_INST_CMPL`, `PM_BRU_FIN`, `PM_BR_MPRED_CMPL`, cache/TLB events, alternate encodings for run-state and marked events, and `MEM_ACCESS` for RIS-based memory profiling.
- Comments distinguish alternates and note where events are intended for load/store profiling or branch tracing.

## Control flow
- No runtime control flow exists. The header is consumed by an includer that defines `EVENT()` to transform the list into enums or sysfs artifacts.

## Dependencies
- Requires an includer-defined `EVENT()` macro.
- Not directly included by the other listed files, but structurally parallels the POWER7 and POWER10 event-list headers in this directory.

## Integration points
- Acts as the event-code inventory for POWER8 PMU code elsewhere in the PowerPC perf stack.
- Documents the encoding patterns that later common code such as `isa207-common.c` supports, especially around memory access events and alternate encodings.

## Risks
- Within this subset it is effectively unreferenced, so stale entries could persist unnoticed if only the direct POWER8 PMU implementation validates them.
- Like the other event-list headers, a wrong encoding contaminates all generated consumers without local type checking.

## Test/build signals
- Build signal is successful inclusion by the POWER8 PMU implementation outside this work-item subset.
- Runtime signal is indirect: named POWER8 perf events and generic/cache mappings rely on these definitions being accurate.
