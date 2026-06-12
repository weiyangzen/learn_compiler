# Research: sources/llvm-project/libcxx/test/std/ranges/range.adaptors/range.lazy.split/adaptor.pass.cpp

## Purpose
Tests `std::views::lazy_split` as a range adaptor object and closure.

## Important APIs/Data Structures
Defines `SomeView`, `NotAView`, and uses `CanBePiped`; validates invocability, non-closure status of the bare adaptor, closure returned by `views::lazy_split(pattern)`, and namespace aliasing with `ranges::views::lazy_split`.

## Control Flow
The runtime sections call direct two-argument form, partial-call form, pipe form, composition before and after transform, and creation of a partial with arbitrary non-range data without completing the call.

## Dependencies
Depends on `<ranges>`, `<array>`, `<string_view>`, `<concepts>`, `<utility>`, assertions, `test_iterators.h`, `test_range.h`, and local `types.h`.

## Integration Points
Integrates the adaptor object with `lazy_split_view` construction and libc++ range adaptor closure machinery.

## Risks
Risks include making the bare adaptor pipeable, rejecting valid partial applications, or wrapping the wrong base view in composed adaptor pipelines.

## Test/Build Signals
Unsupported before C++20; runtime and `static_assert(test())` are used.
