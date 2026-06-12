# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-nullptr-c23.c

## Purpose
This C23 test verifies that `modernize-use-nullptr` applies to C source once the C23 `nullptr` feature is available.

## Important APIs/Data Structures
The fixtures cover pointer assignments, `NULL`, function pointer arguments, pointer returns, casted zero values, parenthesized zero expressions, const pointers, and nested function calls.

## Control Flow
`%check_clang_tidy -std=c23-or-later` runs the check. Each pointer-context zero or `NULL` should be rewritten to `nullptr`, while integer returns and integer arguments remain unchanged.

## Dependencies
It depends on `<stddef.h>` for `NULL`, C23 parser support for `nullptr`, Clang's C implicit-cast analysis, and FileCheck.

## Integration Points
The file links the C-language frontend to the same modernization check normally used in C++ and tests nested implicit cast traversal.

## Risks
Risks include emitting C23 syntax in older C modes, replacing integer zeros, or missing casted null constants like `(int)0` and `(int)0.0f` in pointer contexts.

## Test/Build Signals
Passing requires the expected warnings and fixes in C23 mode, including multiple replacements inside nested calls.
