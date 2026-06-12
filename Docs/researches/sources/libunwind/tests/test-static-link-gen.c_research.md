# Research: sources/libunwind/tests/test-static-link-gen.c

## Purpose
Minimal generic libunwind static-link test that references generic APIs without `UNW_LOCAL_ONLY` to prove static linkage of the public interface.

## Important APIs/Data Structures
- libunwind APIs: unw_get_reg, unw_get_fpreg, unw_set_reg, unw_set_fpreg, unw_resume, unw_create_addr_space, unw_destroy_addr_space, unw_get_accessors, unw_flush_cache, unw_set_caching_policy, unw_set_cache_size, unw_regname
- local entry points: test_generic

## Control Flow
Runtime starts in `test_generic` only if that symbol is `main`; otherwise the file exports helper entry points. The logic is straightforward and mostly linear around the listed functions: test_generic.

## Dependencies
- headers: <stdio.h>, <libunwind.h>
- system/library features touched directly: signal

## Integration Points
- Its single `test_generic` entrypoint is meant to pull generic libunwind symbols into the link; it is more about link integration than runtime behavior.

## Risks
- Signal-based control flow is timing-sensitive and can produce flaky failures when handlers, alternate stacks, or masking semantics differ across libc or kernel versions.

## Test/Build Signals
- Successful completion is primarily signaled by zero exit status.
