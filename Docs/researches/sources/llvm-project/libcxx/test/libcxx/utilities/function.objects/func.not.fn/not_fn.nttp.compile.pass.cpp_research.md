# Research: sources/llvm-project/libcxx/test/libcxx/utilities/function.objects/func.not.fn/not_fn.nttp.compile.pass.cpp

## Purpose

This compile-only test verifies that the C++26 NTTP form `std::not_fn<NTTP>()` always returns an empty type. It covers object, function pointer, and member pointer NTTP callables.

## Important APIs/Data Structures

The test instantiates `std::not_fn` with `std::false_type{}`, a non-empty function object value, a function pointer, a member object pointer, and a member function pointer. Each `decltype` result is checked with `std::is_empty_v`.

## Control Flow

There is no runtime flow. Static assertions are evaluated during compilation.

## Dependencies

The file includes `<functional>` and `<type_traits>`. It is unsupported for C++03 through C++23, effectively requiring the C++26 NTTP overload set.

## Integration Points

This test validates the storage model for `std::not_fn<NTTP>()`, ensuring callable state encoded as a template argument does not become runtime object storage. It complements the nodiscard verify test for the same overload family.

## Risks

An implementation that stores the NTTP callable as a data member would fail for non-empty function objects. Changes to language-mode gating could accidentally run this test before the overload is available.

## Test/Build Signals

The passing signal is successful compilation in C++26 mode with every result type empty. There are no runtime assertions.
