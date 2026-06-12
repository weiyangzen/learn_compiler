# Research: sources/llvm-project/libcxxabi/test/catch_function_03.pass.cpp

## Purpose

This test checks exception matching for `noexcept` function pointer types. It verifies that noexcept function pointers can be caught by non-noexcept handlers where the language permits, while the reverse conversion is rejected.

## Important APIs and Data Structures

`template<bool Noexcept> void f() noexcept(Noexcept)` supplies two function types. `FnType<Noexcept>` aliases `void() noexcept(Noexcept)`. The `check` template varies thrown and caught noexcept-ness.

## Control Flow

`main` runs four `check` combinations. Each throws a pointer to `f<ThrowNoexcept>` and catches `FnType<CatchNoexcept>*`. The handler asserts it only catches when `ThrowNoexcept || !CatchNoexcept`; otherwise the catch-all is expected. `check_deep` throws a pointer to a noexcept function pointer and requires exact nested pointer matching.

## Dependencies

The file requires C++17-era noexcept function types, exceptions, and function pointer typeinfo that preserves noexcept at the correct indirection depth.

## Integration Points

It exercises libcxxabi's function pointer handler matching and qualification-like conversion rules for noexcept function types.

## Risks

Dropping noexcept from typeinfo too aggressively would make deep pointer catches too permissive. Treating non-noexcept functions as convertible to noexcept handlers would violate the expected catch-all path.

## Test and Build Signals

Lit excludes C++03, C++11, C++14, and `no-exceptions`. Passing requires the four conversion cases and the deep pointer exact-match case to follow the asserted truth table.
