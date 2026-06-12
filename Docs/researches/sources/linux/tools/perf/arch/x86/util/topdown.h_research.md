# Research: sources/linux/tools/perf/arch/x86/util/topdown.h

## Purpose
This header declares the x86 topdown helper APIs used by perf stat and evsel/evlist code.

## Important APIs/Data Structures
- Forward declares `struct evsel` and `struct list_head`.
- Declares `topdown_sys_has_perf_metrics()`.
- Declares `arch_is_topdown_slots()` and `arch_is_topdown_metrics()`.
- Declares `topdown_insert_slots_event()`.

## Control Flow
There is no runtime control flow; this is a declaration-only header with an include guard.

## Dependencies
The header includes `<stdbool.h>` for boolean return types. Callers must provide complete definitions for `struct evsel` and `struct list_head` when they use the functions.

## Integration Points
`topdown.c` implements these prototypes, and x86 event list/stat code can include this header to classify topdown events or synthesize slots events.

## Risks
The header does not declare `arch_topdown_sample_read()` even though `topdown.c` defines it; that declaration may live in a generic topdown header. Changes to API placement should avoid duplicate or missing prototypes.

## Test/Build Signals
Successful compilation of files including this header validates the declarations. Functional signals come from topdown metric grouping and slots insertion paths.
