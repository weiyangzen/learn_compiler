# Research: sources/linux/tools/perf/util/annotate-data.h

## Purpose
This header defines the typed-data profiling contract for perf annotate. It declares the data structures used to represent profiled types and members, the input context for locating a memory access, debug statistics, and libdw-dependent type-state APIs.

## Important APIs/data structures
Important structures include `annotated_member`, `type_hist_entry`, `type_hist`, `annotated_data_type`, `data_loc_info`, and `annotated_data_stat`. Under `HAVE_LIBDW_SUPPORT`, it defines `type_state_reg`, `type_state_stack`, `TYPE_STATE_MAX_REGS`, and `type_state`. Public APIs include `find_data_type()`, histogram update/deletion functions, global variable cache deletion, tty/TUI data annotation entry points, member-name lookup, stack-state helpers, global-variable type queries, and `pr_debug_type_name()`.

## Control flow
The header has no runtime control flow, but it controls compilation paths. With libdw, callers get real type-resolution prototypes and type-state definitions. Without libdw, inline stubs return NULL or `-1` and deletion functions become no-ops. TUI support is similarly gated on `HAVE_SLANG_SUPPORT`.

## Dependencies
It includes Linux rbtree/types/compiler headers, DWARF register definitions, and `annotate.h`. When libdw support is enabled, it also includes `debuginfo.h`. Forward declarations reduce direct coupling for perf UI, histogram, map, thread, and evsel types.

## Integration points
`annotate-data.c` implements the declared APIs. Architecture implementations, especially x86 and PowerPC, include this header to update `type_state`. `annotate.c` uses it for pseudo data types, data-type lookup, sample histogram updates, and annotation output.

## Risks
The stubs make data-type features silently unavailable in no-libdw builds unless callers check return values and stats carefully. `TYPE_STATE_MAX_REGS` is a fixed cross-architecture limit and must cover any architecture that participates in instruction tracking. The header includes `annotate.h`, while `annotate.h` forward-declares `annotated_data_type`, so include-order changes need care.

## Test/build signals
Build configurations with and without `HAVE_LIBDW_SUPPORT` and `HAVE_SLANG_SUPPORT` are the main signals. Runtime tests should verify that no-libdw builds fail gracefully, while libdw builds expose type lookup, member names, histograms, and architecture type-state propagation.
