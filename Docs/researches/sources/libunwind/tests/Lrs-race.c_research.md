# Research: sources/libunwind/tests/Lrs-race.c

## Purpose
Stress-tests the local-only fast backtrace/register-state cache under many distinct call sites and concurrent threads.

## Important APIs/Data Structures
`unw_backtrace()`, `unw_set_caching_policy()`, `pthread_create()`, `pthread_join()`.

## Control Flow
Defines a large family of tiny `foo_N()` functions so many distinct instruction pointers are sampled. Worker threads repeatedly call these functions while the test cycles through local caching policies, looking for crashes or obviously short traces.

## Dependencies
Uses local-only libunwind and pthreads.

## Integration Points
Built as `Lrs-race` and linked against `$(LIBUNWIND_local) -lpthread` in `tests/Makefile.am`. It is the clearest stress client for [Gtrace.c](/home/sansha-2/Github/learn_compiler/sources/libunwind/src/x86_64/Gtrace.c).

## Risks
This file is intentionally racy and may expose rare cache lifecycle bugs. Because it mostly asserts “no crash and enough depth,” some logic errors could still slip through.

## Test/Build Signals
Direct check target in `Makefile.am`.
