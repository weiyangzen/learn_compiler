# Research: sources/llvm-project/libcxx/test/libcxx/iterators/contiguous_iterators.verify.cpp

## Purpose
Verifies that non-contiguous iterator types cannot be used where libc++ requires contiguous iterator support.

## Important APIs and Data Structures
- Headers/imports: `<deque>`, `<vector>`, `<array>`.
- Representative tested expressions: `std::__static_bounded_iter<std::deque<int>::iterator, 42> statically_bounded_iter;`.

## Control Flow
The compiler parses the translation unit and the Clang verify harness matches the annotated `expected-*` diagnostics. Success means the intended expressions fail or warn at the annotated locations, not that a runtime path completed.
The annotated diagnostic examples include: `// expected-error-re@*:* {{static assertion failed due to requirement {{.*}}Only contiguous iterators can be adapted by __static_bounded_iter.}}`.

## Dependencies
- No explicit lit feature gates or quoted libc++ test helper headers are present in this file.

## Integration Points
- Classified as a libc++ diagnostic verify test; lit uses the filename suffix and directory placement to choose compile, verify, runtime, or configuration handling.
- Integrates with Clang verify diagnostics through `expected-error`, `expected-warning`, or related comments.

## Risks
- Diagnostic wording, overload resolution, and attribute placement are fragile because success depends on exact `expected-*` annotations.
- Several checks target libc++ internal headers and names, so internal refactors can break the tests even when public standard behavior is unchanged.

## Test and Build Signals
- Source size: 25 lines; test kind: diagnostic verify test.
- Verify signal: 1 `expected-*` diagnostic annotation lines must match compiler output.
- Assertion signal: 1 `assert`, `static_assert`, or `ASSERT_SAME_TYPE` style checks are present.
