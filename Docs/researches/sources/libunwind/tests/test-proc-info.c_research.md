# Research: sources/libunwind/tests/test-proc-info.c

## Purpose
Checks that proc-info lookup failures such as `-UNW_ESTOPUNWIND` are not cached permanently in a custom address space with user-supplied accessors.

## Important APIs/Data Structures
- libunwind APIs: unw_addr_space_t, unw_word_t, unw_proc_info_t, unw_regnum_t, unw_fpreg_t, unw_cursor_t, unw_accessors_t, unw_create_addr_space, unw_set_caching_policy, unw_init_remote, unw_step, unw_destroy_addr_space
- local entry points: find_proc_info, access_mem, access_reg, access_fpreg, get_dyn_info_list_addr, put_unwind_info, resume, get_proc_name, main
- macros/constants: panic

## Control Flow
A synthetic address space is assembled from custom accessor callbacks. `unw_init_remote` seeds a cursor, `unw_step` is called twice, and both calls are expected to return `-UNW_ESTOPUNWIND` rather than caching the first failure or touching callback hooks that should stay unused.

## Dependencies
- headers: <stdio.h>, <string.h>, <libunwind.h>, "compiler.h"

## Integration Points
- Builds a synthetic `unw_accessors_t`, so it integrates at libunwind backend-extension boundaries rather than through OS tracing facilities.

## Risks
- The file is small, but its value is in preserving a narrow regression scenario; over-simplifying it can remove coverage without obvious test harness complaints.

## Test/Build Signals
- The file emits explicit success/failure strings, so log scraping can distinguish intended regressions from silent exits.
- Successful completion is primarily signaled by zero exit status.
