# Research: sources/llvm-project/clang/test/SemaObjCXX/Inputs/nullability-consistency-arrays.h

Source group: `group-006086-cfdbd628d42e`
Grouped report: `Docs/researches/groups/group-006086-cfdbd628d42e_research.md`

## `sources/llvm-project/clang/test/SemaObjCXX/Inputs/nullability-consistency-arrays.h`
Purpose: header-only negative/positive test matrix for Clang’s nullability consistency diagnostics on array parameters in ObjC++ mode. Key knobs are `ARRAYS_CHECKED` and `__cplusplus`; the file verifies when array declarators themselves require `_Nonnull`/`_Nullable`, and when nested pointer elements still trigger pointer-nullability warnings. Important symbols include `triggerConsistencyWarnings`, `pointer_like_or` (used to selectively exercise `va_list` when it is pointer/array-like), `typedef INTS[4]`, and `#pragma clang assume_nonnull` blocks. Integration role: included by higher-level Sema tests to stabilize expected-warning/expected-note behavior across array syntax, typedefs, nested arrays, and `assume_nonnull`. Risks/study notes: this file is intentionally platform-sensitive around `va_list`; it carefully avoids over-testing non-pointer `va_list` layouts, so changes to type canonicalization or nullability placement on arrays/typedefs can break many expectations here.
