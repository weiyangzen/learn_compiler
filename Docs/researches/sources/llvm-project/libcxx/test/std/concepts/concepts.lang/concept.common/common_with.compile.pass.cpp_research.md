# Research: sources/llvm-project/libcxx/test/std/concepts/concepts.lang/concept.common/common_with.compile.pass.cpp

## Purpose
This compile-only test validates `std::common_with<T, U>`, including symmetry, cv/ref stability, valid `common_type_t`, conversion to the common type, and the required relation to `common_reference_with`.

## Important APIs/Data Structures
The main API is `std::common_with` from `<concepts>`. `CheckCommonWith<T, U>()` compares the base concept result against many cv/ref-qualified variants. `HasValidCommonType<T, U>()` checks that `std::common_type_t<T, U>` exists and is symmetric. The file specializes `std::common_type` for several local probe types to model invalid, dull, explicit, and implicit common-type scenarios.

## Control Flow
All behavior is compile-time. The file starts with built-in type matrices for arithmetic, arrays, pointers, functions, member pointers, and member functions. It then covers a large negative matrix for a user type with no default common type, followed by custom `common_type` specializations that isolate individual wording requirements.

## Dependencies
It includes `<concepts>`, `<type_traits>`, and `"test_macros.h"`. `TEST_HAS_NO_INT128` guards extended integer coverage. The file relies on legal test-only specializations of `std::common_type` for user-defined types.

## Integration Points
This test is a direct integration point between libc++ concepts and the type-trait machinery behind `common_type`, `common_reference`, and `convertible_to`.

## Risks
Because `common_with` composes several other library facilities, regressions may originate in `<type_traits>`, `<concepts>`, or compiler conversion rules. The user-provided `std::common_type` specializations are sensitive to standard wording changes.

## Test/Build Signals
The test passes by compiling in C++20 or later. Any incorrect concept composition produces `static_assert` failures, often in the helper expansion for cv/ref variants.
