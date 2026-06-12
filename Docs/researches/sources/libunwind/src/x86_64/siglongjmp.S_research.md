# Research: sources/libunwind/src/x86_64/siglongjmp.S

## Purpose
Provides the continuation helper for `siglongjmp` support in the libunwind setjmp integration.

## Important APIs/Data Structures
Exports `_UI_siglongjmp_cont`.

## Control Flow
Simply returns, relying on surrounding setup code to have restored the right context already.

## Dependencies
Standalone assembly helper.

## Integration Points
Pairs conceptually with `longjmp.S` inside the libunwind setjmp support library referenced by `tests/Makefile.am`.

## Risks
All correctness is pushed into the caller; this file offers no validation or state repair of its own.

## Test/Build Signals
Covered only indirectly through setjmp/siglongjmp library use; no standalone test source is listed here.
