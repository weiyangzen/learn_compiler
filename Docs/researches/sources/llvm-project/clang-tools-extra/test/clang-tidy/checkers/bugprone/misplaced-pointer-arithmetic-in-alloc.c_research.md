# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/misplaced-pointer-arithmetic-in-alloc.c

## Purpose
This C clang-tidy regression test validates `bugprone-misplaced-pointer-arithmetic-in-alloc`, which finds pointer arithmetic accidentally applied to an allocation result rather than to the requested allocation size. The file is C-mode coverage for the checker, not just a C++ duplicate.

## Important APIs/Data Structures
The important surface is C allocation functions (`malloc`, `calloc`, `realloc`, `alloca`), C++ `operator new` and `operator new[]`, casts, size-like arguments, and fix-it relocation of arithmetic.  The local fixtures define functions such as `bad_malloc`, `bad_alloca`, `bad_realloc`, `bad_calloc`, `bad_indirect_alloc`. The comments with `CHECK-MESSAGES`, `CHECK-NOTES`, `CHECK-FIXES`, and related suffixes are part of the test contract because they define exactly which diagnostics, notes, and rewrites the checker must produce.

## Control Flow
The C and C++ files place `+ n` or similar arithmetic after an allocation call. Diagnostics explain that the arithmetic belongs on the size-like argument, and fix checks show the corrected allocation expression. For this specific file, `misplaced-pointer-arithmetic-in-alloc.c` contains 56 source lines and is organized as a sequence of small fixtures rather than as one executable program.  Representative expected warning text includes: `arithmetic operation is applied to the result of malloc() instead of its size-like argument`; `arithmetic operation is applied to the result of alloca() instead of its size-like argument`; `arithmetic operation is applied to the result of realloc() instead of its size-like argument`; `arithmetic operation is applied to the result of calloc() instead of its size-like argument`.

## Dependencies
 The file is mostly self-contained and uses local declarations or minimal built-in language constructs. The external dependency is the LLVM lit `%check_clang_tidy` helper plus FileCheck-style comments embedded in the source. It is driven by `1` `RUN:` directive(s) using `%check_clang_tidy`.

## Integration Points
The file integrates with the clang-tools-extra test suite through its `RUN:` lines and with the named checker `misplaced-pointer-arithmetic-in-alloc` through expected diagnostics in comments. It also integrates with Clang parsing and semantic analysis for the selected language mode, target flags, and checker configuration, so this test is useful when changing either the checker implementation or the frontend behavior that supplies AST nodes and type information.

## Risks
Allocation APIs have different size argument positions, especially `calloc` and `realloc`. The checker must avoid rewriting genuine pointer adjustment and must preserve casts and parentheses. In this file, the encoded risk surface is visible in 9 diagnostic-check lines, 0 note-check lines, 9 fix-it-check lines, and 0 negative-check lines. Those counts matter because removing or broadening a matcher can silently change positive and negative coverage in different ways.

## Test/Build Signals
A passing signal is that `%check_clang_tidy` emits exactly the expected diagnostics and fix-it output for `sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/misplaced-pointer-arithmetic-in-alloc.c` under the configured standard, target, and options. A failing signal would be missing warnings, extra warnings on negative cases, changed wording or source locations in `CHECK` comments, or changed fix-it text where `CHECK-FIXES` is present. This report is based only on the listed source file and its embedded test directives.
