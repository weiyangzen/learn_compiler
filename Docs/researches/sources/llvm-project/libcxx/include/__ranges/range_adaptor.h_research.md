# Research: sources/llvm-project/libcxx/include/__ranges/range_adaptor.h

## Purpose
Provides libc++ support for range adaptor closure objects and pipeline composition with `operator|`.

## Important APIs/Data Structures
`__range_adaptor_closure<_Tp>` is the internal CRTP marker. `__pipeable<_Fn>` wraps a callable as a closure. `_RangeAdaptorClosure` detects valid closures. C++23 exposes public `range_adaptor_closure<_Tp>`.

## Control Flow
`range | closure` invokes the closure with the range. `closure1 | closure2` builds a new pipeable closure using `std::__compose`, so later invocation applies the left closure first and then the right closure.

## Dependencies
Uses concepts for range, invocable, constructible, same-as, class-type checks, `std::invoke`, `std::__compose`, forwarding, decay, and noexcept type traits.

## Integration Points
All pipeable `views::*` objects in this group depend on this file for partial application and composition, including `take`, `split`, `transform`, and `stride`.

## Risks
The closure concept deliberately excludes actual ranges to avoid ambiguous pipe semantics. Incorrect CRTP derivation can fail detection. Composition order must remain standard-compatible.

## Test/Build Signals
Available in C++20 and later, with public `range_adaptor_closure` only in C++23. Tests should cover direct pipe invocation, closure composition, noexcept propagation, and invalid range/closure ambiguity.
