# Research: sources/llvm-project/compiler-rt/lib/builtins/int_util.h

## Purpose
Internal utility declaration/macro header for compiler-rt builtins.

## Important APIs/Data Structures
Defines `compilerrt_abort()` as a macro that passes `__FILE__`, `__LINE__`, and `__func__` to `__compilerrt_abort_impl`. Also defines `COMPILE_TIME_ASSERT` and `REPEAT_N_TIMES` unrolling macros for N up to 4.

## Control Flow
No runtime control flow in the header. Macro expansion captures call-site metadata for aborts and expands fixed repetition at preprocessing time.

## Dependencies
Implemented by `int_util.c`; included through `int_lib.h` in most C builtin files.

## Integration Points
Used by overflow-checking helpers and any builtin needing static assertions or small unrolled code snippets.

## Risks
The abort macro changes call-site metadata and must stay compatible with `int_util.c`. The repetition macros are deliberately limited; expanding the range requires adding explicit definitions.

## Test/Build Signals
Build signal is successful inclusion from C and C++-compatible implementation files. Tests are mostly compile/link checks plus abort-path tests through checked arithmetic builtins.
