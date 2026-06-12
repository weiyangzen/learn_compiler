# Research: sources/llvm-project/libcxx/test/std/concepts/concepts.lang/concept.destructible/destructible.compile.pass.cpp

## Purpose
This compile-only test verifies that `std::destructible<T>` is exactly equivalent to `std::is_nothrow_destructible_v<T>` for selected scalar and user-defined types.

## Important APIs/Data Structures
The main APIs are `std::destructible` and `std::is_nothrow_destructible_v`. Probe structs include `Empty`, `Defaulted`, `Deleted`, `Noexcept`, `NoexceptTrue`, `NoexceptFalse`, `Protected`, `Private`, and `NoexceptDependant<T>`.

## Control Flow
The helper `test<T>()` compares the concept value with the trait value. The non-template `test()` enumerates all probe and scalar types. No runtime result is used.

## Dependencies
The file includes `<concepts>` and `<type_traits>`. It is disabled for pre-C++20 language modes.

## Integration Points
The test directly links libc++'s public concept to the type-trait backend used by construction and object concepts.

## Risks
The relevant risks are deleted or inaccessible destructors and dependent `noexcept` specifications. Implementations that check only destructor existence, not non-throwing destructibility, will fail.

## Test/Build Signals
Passing is successful compilation. Any discrepancy between concept and trait produces a `static_assert` failure.
