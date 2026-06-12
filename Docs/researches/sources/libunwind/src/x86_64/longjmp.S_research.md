# Research: sources/libunwind/src/x86_64/longjmp.S

## Purpose
Provides the x86_64 continuation helper used by libunwind setjmp/longjmp support to jump to an already-selected target IP.

## Important APIs/Data Structures
Exports `_UI_longjmp_cont`.

## Control Flow
Pushes the target instruction pointer held in `%rax` as a synthetic return address, moves the longjmp return value from `%rdx` into `%rax`, and returns.

## Dependencies
Pure assembly helper with no include dependencies.

## Integration Points
Belongs to the libunwind setjmp support linked through `$(LIBUNWIND_setjmp)` in `tests/Makefile.am` for `test-setjmp` and `ia64-test-setjmp`.

## Risks
The helper assumes the surrounding code has already loaded `%rax` and `%rdx` correctly. Any calling-convention mismatch will jump to the wrong place with the wrong result value.

## Test/Build Signals
Build/use signal comes from the setjmp test linkage in `tests/Makefile.am`; there is no dedicated x86_64 test source in the provided subset.
