# Research: sources/llvm-project/libcxx/test/std/utilities/utility/forward/forward_like.verify.cpp

## Purpose
This negative libc++ conformance test checks diagnostics for invalid std::forward_like use. It is intended to compile under the lit verify harness and confirm that rejected uses produce the expected diagnostics.<utility> template <typename T> [[nodiscard]] constexpr auto forward_like(auto&& x) noexcept -> see below; Mandates: T is a referenceable type (3.45 [defns.referenceable])..

## Important APIs/Data Structures
The principal APIs and standard-library entities exercised are `std::forward_like`. Local helper types, aliases, or fixtures visible in this file are `incomplete`, `fp`, `cfp`, `vfp`, `cvfp`, `fpr`, `fprr`. These entities form the assertions for std::forward_like cvref propagation.

## Control Flow
The file is a negative verify test. Control flow centers on `test`. It drives negative compile diagnostics, constexpr evaluation paths.

## Dependencies
standard/library headers: `<utility>`.

## Integration Points
Integrates with the core forwarding utility tests that many libc++ templates depend on for value-category preservation.

## Risks
Diagnostic wording and overload participation can change; expected-error annotations must track intended rejection without overfitting unrelated compiler messages; Lit feature annotations control where the test runs, so stale annotations can hide regressions or create false failures on unsupported modes.

## Test/Build Signals
lit `verify` test: expected diagnostics are part of the pass condition; contains `expected-error` annotations; lit annotations include REQUIRES: std-at-least-c++23.
