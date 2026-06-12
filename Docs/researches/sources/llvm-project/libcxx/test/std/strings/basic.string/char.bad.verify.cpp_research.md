# Research: sources/llvm-project/libcxx/test/std/strings/basic.string/char.bad.verify.cpp

## Purpose
This negative compile-time verification covers `std::basic_string` constraints or range conformance. It is scoped as a libc++ standard-library test and validates observable standard behavior rather than implementation internals.

## Important APIs/Data Structures
The file documents and exercises `<string>`; `expected-error-re@*:* {{static assertion failed{{.*}}Character type of basic_string must not be an array}}`; `expected-error-re@*:* {{static assertion failed{{.*}}Character type of basic_string must be trivially copyable}}`; `expected-error-re@*:* {{static assertion failed{{.*}}Character type of basic_string must be trivially default constructible}}`; `expected-error-re@*:* {{static assertion failed{{.*}}Character type of basic_string must be standard-layout}}`. The concrete code references `std::basic_string<C`, `std::basic_string<NotStandardLayout`, `std::basic_string<NotTriviallyCopyable`, `std::basic_string<NotTriviallyDefaultConstructible`, `std::is_array<C>::value`, `std::is_standard_layout<NotStandardLayout>::value`, `std::is_trivially_copyable<NotTriviallyCopyable>::value`, `std::is_trivially_default_constructible<NotTriviallyDefaultConstructible>::value`.

## Control Flow
`main` runs a sequence of focused scenarios, usually separated into small braced blocks (4 visible block starter(s)). compile-time assertions verify types, concepts, noexcept, or constexpr behavior the verify test intentionally compiles invalid code and matches annotated diagnostics runtime assertions compare returned values, object state, iterators, and strings after each operation Helper/test functions present: f.

## Dependencies
Standard/library includes: `string`, `type_traits`. Local libc++ test dependencies: `test_traits.h`. Feature/test macros seen: none visible in this file.

## Integration Points
Integrates with `<string>` ABI-sensitive storage, allocators, traits, literal namespaces, iterator/range concepts, and sanitizer annotations used by libc++ string tests. Because this is a `.verify.cpp` file, it plugs into the test runner as an expected-diagnostics compile test.

## Risks
diagnostic wording and overload-resolution paths can change, making expected-error annotations brittle.

## Test/Build Signals
Test mode: verify/expected-diagnostics compile test. Signals: 4 compile-time assertion(s), 4 expected diagnostic marker(s). Additional build signals: participates in constexpr/type-check build coverage.
