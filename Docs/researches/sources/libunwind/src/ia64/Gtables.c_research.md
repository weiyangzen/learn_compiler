# Research: sources/libunwind/src/ia64/Gtables.c

## Purpose
- This file is the IA-64 unwind-table search and module-discovery backend. It locates the right unwind entry for a given IP, extracts unwind-info payloads, discovers dynamic-registration lists, and validates cached module data.
- It is the main bridge from loaded binaries or kernel unwind tables to the parser and proc-info layers.

## Important APIs/Data Structures
- Major entry points are `unw_search_ia64_unwind_table()`, `_Uia64_find_dyn_list()`, `tdep_find_proc_info()`, `tdep_put_unwind_info()`, and `ia64_local_validate_cache()`.
- Important data structures include `struct ia64_table_entry`, `unw_dyn_info_t`, and local or remote unwind-info tables described by `UNW_INFO_FORMAT_TABLE` or `UNW_INFO_FORMAT_REMOTE_TABLE`.
- Module-discovery helpers such as `callback()` for `dl_iterate_phdr()` and `get_kernel_table()` feed the same table search path with different sources of unwind metadata.

## Control Flow
- The file implements both local and remote table lookup: local search uses direct memory access, while remote search performs a binary search by reading table-entry fields through address-space accessors.
- `unw_search_ia64_unwind_table()` finds the matching entry, validates the unwind header, optionally internalizes unwind payload bytes, resolves a personality handler if present, and fills `unw_proc_info_t` with range, LSDA, GP, and handler data.
- The lower half of the file discovers module tables through `dl_iterate_phdr()`, Linux `getunwind()` for kernel tables, or HP-UX loader APIs, then validates caches by tracking shared-object removals and flushing stale entries when necessary.

## Dependencies
- The file depends on `unwind_i.h`, standard loader interfaces such as `<link.h>` or HP-UX equivalents, optional `getunwind()` support, and the address-space accessor contract for remote memory.
- It also depends on the parser and script layers respecting the ownership rules for `pi->unwind_info`, which may point directly at local memory or to heap-copied remote data.

## Integration Points
- This file is the proc-info backend used by `Gparser.c` and any public API that needs unwind metadata for a current IP.
- Dynamic-registration discovery, module enumeration, and cache validation all integrate here so the rest of the IA-64 backend can ask a simpler question: 'give me unwind info for this IP.'

## Risks
- The code spans local modules, remote tables, kernel unwind metadata, and cache invalidation, so it carries both ABI risks and platform-loader risks.
- Ownership of `pi->unwind_info` is subtle: local tables can be referenced in place while remote tables may be copied, and cleanup behavior changes with address-space locality.

## Test/Build Signals
- Key runtime signals are successful module discovery through `dl_iterate_phdr()`, correct table matches for IPs inside known modules, and cache flushes when mappings are removed.
- Build signals depend on whichever platform features are enabled, especially loader callbacks and optional kernel unwind-table support.
