# Research: sources/llvm-project/libcxx/test/std/strings/basic.string/string.capacity/reserve.removed_in_cxx26.verify.cpp

## Purpose
This negative compile-time verification covers `std::basic_string` capacity and size-management APIs. It is scoped as a libc++ standard-library test and validates observable standard behavior rather than implementation internals.

## Important APIs/Data Structures
The file documents and exercises `<string>`; `void reserve(); // Removed in C++26`. The concrete code references `std::string`.

## Control Flow
`main` runs a sequence of focused scenarios, usually separated into small braced blocks (0 visible block starter(s)). the verify test intentionally compiles invalid code and matches annotated diagnostics Helper/test functions present: f.

## Dependencies
Standard/library includes: `string`. Local libc++ test dependencies: none visible in this file. Feature/test macros seen: `UNSUPPORTED`.

## Integration Points
Integrates with `<string>` ABI-sensitive storage, allocators, traits, literal namespaces, iterator/range concepts, and sanitizer annotations used by libc++ string tests. Because this is a `.verify.cpp` file, it plugs into the test runner as an expected-diagnostics compile test.

## Risks
diagnostic wording and overload-resolution paths can change, making expected-error annotations brittle; string storage behavior depends on SSO, allocator limits, and sanitizer annotations.

## Test/Build Signals
Test mode: verify/expected-diagnostics compile test. Signals: 1 expected diagnostic marker(s). Additional build signals: has UNSUPPORTED constraints, contains standard-version gates. Runner directives: c++03, c++11, c++14, c++17, c++20, c++23.
