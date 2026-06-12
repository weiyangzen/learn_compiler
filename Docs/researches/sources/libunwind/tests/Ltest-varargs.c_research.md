# Research: sources/libunwind/tests/Ltest-varargs.c

## Purpose
Ensures local-only `unw_backtrace()` can walk a deliberately non-inlined varargs-heavy call chain deeply enough to look credible.

## Important APIs/Data Structures
`unw_backtrace()`, GCC `optimize(0)` attributes, C varargs.

## Control Flow
The recursive varargs function `a()` builds several stack frames before eventually reaching `c()` and `b()`, where `unw_backtrace()` captures up to 20 PCs. The test only requires at least seven frames, making it a structural sanity check rather than exact-frame matching.

## Dependencies
Uses local-only libunwind and standard C varargs support.

## Integration Points
Built as `Ltest-varargs` and linked against `$(LIBUNWIND_local)` in `tests/Makefile.am`.

## Risks
The depth threshold assumes the compiler respects `NOINLINE` and optimization attributes. More aggressive inlining could make the test fail for reasons unrelated to unwinding.

## Test/Build Signals
Direct check target in `Makefile.am`.
