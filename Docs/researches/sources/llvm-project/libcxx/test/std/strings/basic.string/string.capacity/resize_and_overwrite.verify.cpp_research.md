# Research: sources/llvm-project/libcxx/test/std/strings/basic.string/string.capacity/resize_and_overwrite.verify.cpp

## Purpose
This negative compile-time verification covers `std::basic_string` capacity and size-management APIs. It is scoped as a libc++ standard-library test and validates observable standard behavior rather than implementation internals.

## Important APIs/Data Structures
The file documents and exercises `<string>`; `template<class Operation>`; `void resize_and_overwrite(size_type n, Operation op)`. The concrete code references `std::size_t`, `std::string`.

## Control Flow
`main` runs a sequence of focused scenarios, usually separated into small braced blocks (0 visible block starter(s)). compile-time assertions verify types, concepts, noexcept, or constexpr behavior the verify test intentionally compiles invalid code and matches annotated diagnostics Helper/test functions present: test_bool_return_type, test_pointer_return_type, test_float_return_type.

## Dependencies
Standard/library includes: `string`. Local libc++ test dependencies: none visible in this file. Feature/test macros seen: none visible in this file.

## Integration Points
Integrates with `<string>` ABI-sensitive storage, allocators, traits, literal namespaces, iterator/range concepts, and sanitizer annotations used by libc++ string tests. Because this is a `.verify.cpp` file, it plugs into the test runner as an expected-diagnostics compile test.

## Risks
diagnostic wording and overload-resolution paths can change, making expected-error annotations brittle; string storage behavior depends on SSO, allocator limits, and sanitizer annotations.

## Test/Build Signals
Test mode: verify/expected-diagnostics compile test. Signals: 4 expected diagnostic marker(s). Additional build signals: has REQUIRES constraints, participates in constexpr/type-check build coverage. Runner directives: std-at-least-c++23.
