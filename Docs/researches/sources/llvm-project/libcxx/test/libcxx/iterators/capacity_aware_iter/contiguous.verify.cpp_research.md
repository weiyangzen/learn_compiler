# Research: sources/llvm-project/libcxx/test/libcxx/iterators/capacity_aware_iter/contiguous.verify.cpp

## Purpose
Verifies that `std::__capacity_aware_iterator` is not incorrectly accepted as a contiguous iterator in contexts that require contiguous guarantees.

## Important APIs and Data Structures
- Headers/imports: `<__iterator/capacity_aware_iterator.h>`, `"test_iterators.h"`.
- Local declarations: `void test() {`.
- Representative tested expressions: `std::__capacity_aware_iterator<cpp20_random_access_iterator<int*>, int[], 0>`; `v1; // expected-error@*:* {{static assertion failed: __capacity_aware_iterator can only be used with contiguous iterators}}`; `std::__capacity_aware_iterator<cpp20_input_iterator<int*>, int[], 0>`; `v2; // expected-error@*:* {{static assertion failed: __capacity_aware_iterator can only be used with contiguous iterators}}`; `std::__capacity_aware_iterator<bidirectional_iterator<int*>, int[], 0>`; `v3; // expected-error@*:* {{static assertion failed: __capacity_aware_iterator can only be used with contiguous iterators}}`; `std::__capacity_aware_iterator<cpp20_output_iterator<int*>, int[], 0>`; `v4; // expected-error@*:* {{static assertion failed: __capacity_aware_iterator can only be used with contiguous iterators}}`.
- Test support data structures/helpers come from `"test_iterators.h"`.

## Control Flow
The compiler parses the translation unit and the Clang verify harness matches the annotated `expected-*` diagnostics. Success means the intended expressions fail or warn at the annotated locations, not that a runtime path completed.
Entry/helper shape observed in the source: `void test() {`.
The annotated diagnostic examples include: `v1; // expected-error@*:* {{static assertion failed: __capacity_aware_iterator can only be used with contiguous iterators}}`; `v2; // expected-error@*:* {{static assertion failed: __capacity_aware_iterator can only be used with contiguous iterators}}`; `v3; // expected-error@*:* {{static assertion failed: __capacity_aware_iterator can only be used with contiguous iterators}}`; `v4; // expected-error@*:* {{static assertion failed: __capacity_aware_iterator can only be used with contiguous iterators}}`.

## Dependencies
- Lit directive: `REQUIRES: std-at-least-c++26`
- Shared libc++ test helper: `"test_iterators.h"`

## Integration Points
- Classified as a libc++ diagnostic verify test; lit uses the filename suffix and directory placement to choose compile, verify, runtime, or configuration handling.
- Integrates with Clang verify diagnostics through `expected-error`, `expected-warning`, or related comments.
- Shares portability and fixture logic with the broader libc++ test harness through the quoted helper headers listed above.

## Risks
- Diagnostic wording, overload resolution, and attribute placement are fragile because success depends on exact `expected-*` annotations.
- Several checks target libc++ internal headers and names, so internal refactors can break the tests even when public standard behavior is unchanged.

## Test and Build Signals
- Source size: 30 lines; test kind: diagnostic verify test.
- Active lit metadata: `REQUIRES: std-at-least-c++26`.
- Verify signal: 5 `expected-*` diagnostic annotation lines must match compiler output.
