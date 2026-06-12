# Research: sources/libunwind/tests/test-static-link-loc.c

## Purpose
Local-only static-link test that performs a real backtrace to confirm static linkage of the local unwinding path and procedure-name lookup.

## Important APIs/Data Structures
- libunwind APIs: unw_get_reg, unw_get_fpreg, unw_set_reg, unw_set_fpreg, unw_resume, unw_create_addr_space, unw_destroy_addr_space, unw_get_accessors, unw_flush_cache, unw_set_caching_policy, unw_set_cache_size, unw_regname
- local entry points: test_local, main
- macros/constants: UNW_LOCAL_ONLY

## Control Flow
Runtime starts in `main` only if that symbol is `main`; otherwise the file exports helper entry points. The logic is straightforward and mostly linear around the listed functions: test_local, main.

## Dependencies
- headers: <stdio.h>, <libunwind.h>, "compiler.h"
- system/library features touched directly: signal

## Integration Points
- Uses `UNW_LOCAL_ONLY`, so it is coupled to builds that compile the local fast path into the binary rather than resolving only generic remote accessors.

## Risks
- Signal-based control flow is timing-sensitive and can produce flaky failures when handlers, alternate stacks, or masking semantics differ across libc or kernel versions.

## Test/Build Signals
- Successful completion is primarily signaled by zero exit status.
