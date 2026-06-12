# Research: sources/llvm-project/libcxx/test/std/utilities/any/any.class/any.cons/value.pass.cpp

## Purpose
This test validates the forwarding value constructor `std::any(Value&&)`. It checks lvalue copy and rvalue move behavior for small and large objects, exception propagation, overload exclusion for in-place tags, non-copyable constraints, and a regression for constraint meta-recursion.

## Important APIs/Data Structures
The central API is `template<class Value> any(Value&&)`. The file uses helper types from `any_helpers.h`, `std::in_place_type_t`, `std::in_place_t`, `std::is_constructible`, `std::is_convertible`, and two template functions whose default arguments query `std::is_copy_constructible`.

## Control Flow
`main` runs `test_copy_move_value` for small and large types, throwing-copy checks, throwing-move checks, SFINAE constraints, and the no-recursion regression. The copy/move test constructs `std::any` from both an lvalue and an rvalue and inspects counters. The SFINAE block ensures tag dispatch does not accidentally bind to the generic value constructor.

## Dependencies
The file includes `<any>`, `<cassert>`, `<type_traits>`, `any_helpers.h`, `count_new.h`, and `test_macros.h`.

## Integration Points
This test guards the overload set around `std::any` construction, especially the boundary between value construction and `in_place_type` construction. It also integrates with libc++ regression coverage for LLVM PR176877.

## Risks
Template constraint regressions may appear only in unusual user types that convert to or from `std::any`, so this file's regression case is important but not exhaustive. Exception tests are absent in no-exception builds.

## Test/Build Signals
It is disabled for standards before C++17. Passing requires correct runtime counter behavior, expected exceptions, and compile-time SFINAE results.
