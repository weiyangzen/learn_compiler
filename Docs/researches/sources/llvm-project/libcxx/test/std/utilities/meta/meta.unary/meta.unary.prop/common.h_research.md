# Research: sources/llvm-project/libcxx/test/std/utilities/meta/meta.unary/meta.unary.prop/common.h

## Purpose
This header is a shared fixture library for the `meta.unary.prop` tests. It centralizes small class, union, enum, conversion, and inheritance shapes used to probe property traits without duplicating those definitions in every test file.

## Important APIs/Data Structures
- Primary API under test: `shared meta.unary.prop fixture types`.
- Direct includes: `"test_macros.h"`.
- Notable local fixtures/helpers: `TrivialNotNoexcept`, `NotEmpty`, `bit_zero`, `A`, `Base`, `Derived`, `Empty`, `Abstract`, `NonPODClass`, `T`, `RefType`, `ConvertsToRef`.

## Control Flow
- This header has no executable control flow. It contributes declarations and simple definitions behind standard-version guards, so including tests can instantiate the relevant trait probes without owning the fixture definitions locally.

## Dependencies
- No file-local lit restrictions are declared; the broader libc++ test configuration selects applicable language modes and features.
- Header dependencies are limited to `"test_macros.h"`.
- Depends on libc++ `<type_traits>` and local `test_macros.h` feature macros for standard-version gated assertions.
- Uses `TEST_STD_VER` gates, so coverage varies across C++03/11/14/17/20/23/26 modes.

## Integration Points
- Lives under libc++ `std/utilities/meta/meta.unary`, so it integrates with the type-traits conformance suite rather than production library code. Failures point at libc++ trait implementation, compiler builtins used by those traits, or standard-version gating in `<type_traits>`. The report path mirrors the source path so checklist automation can associate this research item with `sources/llvm-project/libcxx/test/std/utilities/meta/meta.unary/meta.unary.prop/common.h`.

## Risks
- False positives are possible if `shared meta.unary.prop fixture types` is implemented with compiler intrinsics whose behavior differs across Clang, GCC, MSVC, or language modes.
- Noexcept-sensitive traits can regress when exception specifications or defaulted special members are modeled incorrectly.

## Test/Build Signals
- Test kind: `ordinary pass file` in the libc++ lit suite.
- Assertion signals in source: 0 textual `static_assert` entries and 0 textual runtime `assert(` entries.
