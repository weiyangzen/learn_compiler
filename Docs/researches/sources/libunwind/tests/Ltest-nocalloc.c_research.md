# Research: sources/libunwind/tests/Ltest-nocalloc.c

## Purpose
Checks that local-only fast backtracing performs no heap allocation through either `malloc()` or `calloc()` even under heavy thread-specific-data pressure.

## Important APIs/Data Structures
Interposed `calloc()`/`malloc()`, `pthread_key_create()`, `unw_backtrace()`.

## Control Flow
Creates and leaks 100 pthread keys so thread-local storage is populated, interposes both allocators, then runs `unw_backtrace()` with `in_unwind` set. Any allocator call during the walk increments an error counter and fails the test.

## Dependencies
Uses local-only libunwind, dynamic-loader lookup, and pthread TSD APIs.

## Integration Points
Built as `Ltest-nocalloc` and linked with `$(LIBUNWIND_local) @DLLIB@ -lpthread` in `tests/Makefile.am`.

## Risks
Allocator interposition is runtime-specific and easy to make reentrant. The test is especially useful around the thread-local cache logic in [Gtrace.c](/home/sansha-2/Github/learn_compiler/sources/libunwind/src/x86_64/Gtrace.c).

## Test/Build Signals
Direct check target in `Makefile.am`.
