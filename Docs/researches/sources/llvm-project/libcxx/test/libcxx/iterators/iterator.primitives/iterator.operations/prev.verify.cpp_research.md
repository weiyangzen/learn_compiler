# Research: sources/llvm-project/libcxx/test/libcxx/iterators/iterator.primitives/iterator.operations/prev.verify.cpp

## Purpose
Verifies invalid `std::prev` usage diagnostics for an iterator category that cannot satisfy the requested operation.

## Important APIs and Data Structures
- Headers/imports: `<iterator>`, `"test_iterators.h"`.
- Local declarations: `void test() {`.
- Representative tested expressions: `it = std::prev(it);`.
- Test support data structures/helpers come from `"test_iterators.h"`.

## Control Flow
The compiler parses the translation unit and the Clang verify harness matches the annotated `expected-*` diagnostics. Success means the intended expressions fail or warn at the annotated locations, not that a runtime path completed.
Entry/helper shape observed in the source: `void test() {`.
The annotated diagnostic examples include: `// expected-error-re@*:* {{static assertion failed due to requirement {{.*}}: Attempt to prev(it) with a non-bidirectional iterator}}`.

## Dependencies
- Shared libc++ test helper: `"test_iterators.h"`

## Integration Points
- Classified as a libc++ diagnostic verify test; lit uses the filename suffix and directory placement to choose compile, verify, runtime, or configuration handling.
- Integrates with Clang verify diagnostics through `expected-error`, `expected-warning`, or related comments.
- Shares portability and fixture logic with the broader libc++ test harness through the quoted helper headers listed above.

## Risks
- Diagnostic wording, overload resolution, and attribute placement are fragile because success depends on exact `expected-*` annotations.

## Test and Build Signals
- Source size: 19 lines; test kind: diagnostic verify test.
- Verify signal: 1 `expected-*` diagnostic annotation lines must match compiler output.
