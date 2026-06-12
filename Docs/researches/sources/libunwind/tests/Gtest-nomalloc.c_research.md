# Research: sources/libunwind/tests/Gtest-nomalloc.c

## Purpose
Checks that ordinary generic local unwinding does not allocate heap memory while a backtrace is in progress.

## Important APIs/Data Structures
`dlsym()`, custom `malloc()`, `unw_getcontext()`, `unw_init_local()`, `unw_step()`, `unw_get_reg()`.

## Control Flow
Interposes `malloc()`, marks `in_unwind` while walking a short backtrace, and counts any allocator calls made during the unwind. The test fails if any such call occurs.

## Dependencies
Uses `RTLD_NEXT` through `<dlfcn.h>` and libunwind.

## Integration Points
Shipped as `Gtest-nomalloc.c` in `EXTRA_DIST`; the local-only target actually wired in `Makefile.am` is `Ltest-nomalloc`, which includes this source.

## Risks
Interposition itself can be platform-specific, and the generic test depends on dynamic loader behavior not recursing unexpectedly into `malloc()`.

## Test/Build Signals
The local-only build target `Ltest-nomalloc` is declared in `Makefile.am`; this generic source is the body it reuses.
