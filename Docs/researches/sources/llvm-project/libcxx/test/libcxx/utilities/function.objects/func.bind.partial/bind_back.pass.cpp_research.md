# Research: sources/llvm-project/libcxx/test/libcxx/utilities/function.objects/func.bind.partial/bind_back.pass.cpp

## Purpose

This libc++ test validates the internal `std::__bind_back` utility. Although not a standard API, libc++ uses it internally and tests it as if it were a candidate standard facility.

## Important APIs/Data Structures

The main API under test is `std::__bind_back(F&&, Args&&...)`, returning an unspecified callable type that stores a function and trailing bound arguments. Helper types include `CopyMoveInfo` for value-category tracking, `is_bind_backable` for SFINAE detection, callable wrappers from `callable_types.h`, and `Elem<X>`/`MakeTuple` for constexpr tuple comparisons.

## Control Flow

`test()` exercises multiple usage families: no bound arguments, only bound arguments, mixed call-time and bound arguments, basic arithmetic lambdas, reference-wrapper handling, member-function pointers, copying of bound values, value-category propagation, cv-ref-qualified `operator()` dispatch, constructor and assignment properties, SFINAE friendliness, and invalid invocation detection.

`main` runs `test()` at runtime and with `static_assert(test())`, so the covered behavior must be constexpr-capable in supported language modes.

## Dependencies

The file includes `<functional>`, `<cassert>`, `<tuple>`, and `<utility>`, plus `callable_types.h` and `test_macros.h`. It is unsupported before C++20.

## Integration Points

The test protects libc++ internals used to implement partial application utilities and related function-object adapters. It also verifies interaction with `std::invoke`, pointer-to-member calls, `std::reference_wrapper`, and type traits such as `std::is_invocable_v`.

## Risks

Because `__bind_back` is private, implementation refactors can alter the unspecified return type while still needing to preserve observable callable behavior. Cv-ref overload selection is especially fragile: the wrapper must not fall back to a differently qualified underlying call. Move-only and non-copyable inputs also create subtle SFINAE and storage risks.

## Test/Build Signals

Passing signals include successful C++20-or-later compilation, all `static_assert`s passing, and no runtime assertion failures. Failures often identify either ordering of bound arguments, incorrect forwarding/value category, unsupported move-only storage, or insufficient SFINAE constraints.
