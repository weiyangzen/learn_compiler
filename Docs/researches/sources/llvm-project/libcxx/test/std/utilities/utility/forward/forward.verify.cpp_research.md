# Research: sources/llvm-project/libcxx/test/std/utilities/utility/forward/forward.verify.cpp

## Purpose
This negative libc++ conformance test checks diagnostics for invalid std::forward instantiations. It is intended to compile under the lit verify harness and confirm that rejected uses produce the expected diagnostics.test forward expected-error-re@*:* 1 {{static assertion failed{{.*}}cannot forward an rvalue as an lvalue}}.

## Important APIs/Data Structures
The principal APIs and standard-library entities exercised are `std::forward`. Local helper types, aliases, or fixtures visible in this file are `A`. These entities form the assertions for std::forward/std::move forwarding utilities.

## Control Flow
The file is a negative verify test. Control flow centers on `source`, `main`. It drives negative compile diagnostics.

## Dependencies
standard/library headers: `<utility>`; test-support headers or local helpers: `test_macros.h`.

## Integration Points
Integrates with the core forwarding utility tests that many libc++ templates depend on for value-category preservation.

## Risks
Diagnostic wording and overload participation can change; expected-error annotations must track intended rejection without overfitting unrelated compiler messages.

## Test/Build Signals
lit `verify` test: expected diagnostics are part of the pass condition; contains `expected-error` annotations.
