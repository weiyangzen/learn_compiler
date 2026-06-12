# Research: sources/llvm-project/libcxx/test/libcxx/containers/sequences/vector/nodiscard.verify.cpp

## Purpose
Verifies libc++ `[[nodiscard]]` diagnostics for the vector API surface by intentionally discarding return values in a `.verify.cpp` test.

## Important APIs/Data Structures
Includes: `type_traits`, `vector`. Primary API/member references: `at`, `begin`, `end`, `cbegin`, `cend`, `rbegin`, `rend`, `front`, `back`, `empty`, `size`, `data`, `get_allocator`, `value`. Local functions: `test`, `test_non_vector_bool`, `instantiate`.

## Control Flow
The test is compiled by libc++ lit in verify mode. It instantiates the targeted templates, intentionally triggers or suppresses diagnostics, and FileCheck-style comments (``expected-warning``) define the expected compiler outcome.

## Dependencies
Depends on libc++ lit infrastructure and the headers named in the source file.

## Integration Points
This report maps to a libc++ test-suite entry for `std::vector`. It integrates with upstream lit feature selection through file comments, with compile/verify/pass naming conventions, and with shared libc++ test headers when present. Failures point at either public container API conformance or libc++-specific debug, ABI, sanitizer, or diagnostic behavior.

## Risks
Expected-warning/error line counts can drift when overload sets or diagnostic wording changes.

## Test/Build Signals
Test mode: verify compile. Expected signals include `expected-warning`. Lit directives present: none observed. A successful signal is clean compilation for compile tests, matching diagnostics for verify tests, or zero process exit after assertions for pass tests.
