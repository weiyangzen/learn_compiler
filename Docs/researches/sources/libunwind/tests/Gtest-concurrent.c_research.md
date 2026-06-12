# Research: sources/libunwind/tests/Gtest-concurrent.c

## Purpose
Verifies that generic concurrent unwinding works across all libunwind caching policies.

## Important APIs/Data Structures
`pthread_create()`, `pthread_join()`, `signal()`, `pthread_kill()`, `unw_set_caching_policy()`, `unw_getcontext()`, `unw_init_local()`, `unw_step()`, `unw_get_reg()`.

## Control Flow
For each caching mode (`NONE`, `GLOBAL`, `PER_THREAD`), spawns 128 threads with small stacks. Each thread installs a signal handler, self-sends `SIGUSR1`, and performs an unwind in the handler; the main thread then joins everyone and fails if any unwind reported an error.

## Dependencies
Uses pthreads and libunwind.

## Integration Points
Built as `Gtest-concurrent` and linked against both generic/local libunwind plus `-lpthread` in `tests/Makefile.am`. `Ltest-concurrent.c` is the local-only mirror.

## Risks
This is explicitly race-oriented test code. Failures may be intermittent and heavily timing-dependent, especially when cache initialization or teardown is wrong.

## Test/Build Signals
Direct check target in `Makefile.am`.
