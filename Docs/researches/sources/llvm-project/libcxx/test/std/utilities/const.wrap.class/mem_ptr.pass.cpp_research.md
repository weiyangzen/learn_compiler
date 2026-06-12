# Research: sources/llvm-project/libcxx/test/std/utilities/const.wrap.class/mem_ptr.pass.cpp

## Purpose

This test verifies `std::constant_wrapper` support for pointer-to-member expressions through `operator->*`.

## Important APIs/Data Structures

The target operator is `operator->*(L, R)` for constexpr-parameter operands. Fixtures include `S` with `member`, global `constexpr S s`, `WithOps`, `OpsReturnNonStructural`, and concepts `HasPtrToMem` and `HasNoexceptPtrToMem`.

## Control Flow

Static assertions validate operator availability for wrapper and runtime member pointers. `test()` covers builtin `->*` with two wrappers, mixed wrapper/runtime member pointer access, a custom user-defined `operator->*`, non-structural return fallback, and `std::integral_constant` interoperability.

## Dependencies

It includes `<cassert>`, `<concepts>`, `<utility>`, and `helpers.h`. C++26 mode is required, and unused-value warnings are disabled.

## Integration Points

This file covers a less-common operator not handled by the broad binary operator test. It also supports call/subscript tests that exercise member access through `std::invoke`-like paths.

## Risks

Pointer-to-member syntax has distinct builtin behavior, so treating it like ordinary binary operators can produce wrong references or values. Non-structural custom results must not become wrapper template arguments.

## Test/Build Signals

Concept static assertions validate constraints and `noexcept`. Runtime and constexpr assertions check produced values and result categories.
