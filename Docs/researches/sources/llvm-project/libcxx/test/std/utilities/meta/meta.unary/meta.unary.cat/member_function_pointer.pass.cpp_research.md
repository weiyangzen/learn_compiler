# Research: sources/llvm-project/libcxx/test/std/utilities/meta/meta.unary/meta.unary.cat/member_function_pointer.pass.cpp

## Purpose
This libc++ conformance test validates that std::is_member_function_pointer identifies its own core type category while the neighboring unary category traits reject the same type. It is primarily an exclusivity test for the `<type_traits>` category lattice.

## Important APIs/Data Structures
- Primary API under test: `std::is_member_function_pointer`.
- Direct includes: `<type_traits>`, `"test_macros.h"`.
- Notable local fixtures/helpers: `test_member_function_pointer_imp`, `test_member_function_pointer`, `incomplete_type`, `T`, `Class`.

## Control Flow
- The file instantiates a small template helper for representative `std::is_member_function_pointer` operands and cv-qualified variants. Each instantiation performs a fixed block of `static_assert`s proving that only the expected category trait is true. `main` drives the instantiation set and then returns success; there is no runtime state beyond compile-time assertion checking.

## Dependencies
- No file-local lit restrictions are declared; the broader libc++ test configuration selects applicable language modes and features.
- Header dependencies are limited to `<type_traits>`, `"test_macros.h"`.
- Depends on libc++ `<type_traits>` and local `test_macros.h` feature macros for standard-version gated assertions.
- Uses `TEST_STD_VER` gates, so coverage varies across C++03/11/14/17/20/23/26 modes.

## Integration Points
- Lives under libc++ `std/utilities/meta/meta.unary`, so it integrates with the type-traits conformance suite rather than production library code. Failures point at libc++ trait implementation, compiler builtins used by those traits, or standard-version gating in `<type_traits>`. The report path mirrors the source path so checklist automation can associate this research item with `sources/llvm-project/libcxx/test/std/utilities/meta/meta.unary/meta.unary.cat/member_function_pointer.pass.cpp`.

## Risks
- False positives are possible if `std::is_member_function_pointer` is implemented with compiler intrinsics whose behavior differs across Clang, GCC, MSVC, or language modes.
- Incomplete-type probes are sensitive to standard wording and compiler SFINAE behavior.
- Noexcept-sensitive traits can regress when exception specifications or defaulted special members are modeled incorrectly.

## Test/Build Signals
- Test kind: `ordinary pass file` in the libc++ lit suite.
- Assertion signals in source: 15 textual `static_assert` entries and 0 textual runtime `assert(` entries.
- Runtime pass condition is normal process exit after all assertions and compile-time checks succeed.
