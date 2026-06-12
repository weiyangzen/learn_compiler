# Research: sources/llvm-project/libcxx/test/libcxx/utilities/expected/expected.expected/and_then.mandates.verify.cpp

## Purpose
Verifies C++23 `std::expected::and_then` mandate diagnostics for all value-category overloads.

## Important APIs/Data Structures
`std::expected`, `and_then`, `std::move`, function return types, and `expected` error_type matching.

## Control Flow
For `&`, `const&`, `&&`, and `const&&`, the test passes a callable returning a non-`expected` and a callable returning `expected` with a different error type. Each case expects static assertion diagnostics and related template-instantiation notes.

## Dependencies
Includes `<expected>` and `<utility>`; unsupported before C++23.

## Integration Points
Guards constraints/mandates on monadic expected composition.

## Risks
Diagnostic wording and secondary errors can vary, so regex expectations are used. It intentionally compiles invalid code.

## Test/Build Signals
Passing means invalid `and_then` callables are rejected with the expected mandate diagnostics.
