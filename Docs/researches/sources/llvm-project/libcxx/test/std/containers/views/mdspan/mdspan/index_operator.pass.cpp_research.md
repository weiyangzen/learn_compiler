# Research: sources/llvm-project/libcxx/test/std/containers/views/mdspan/mdspan/index_operator.pass.cpp

Purpose: validates mdspan unchecked element access through `operator[]` overloads using variadic indices, `std::array`, and `std::span` index lists.

Important APIs/data structures: `std::mdspan`, `std::extents`, `std::dextents`, `std::array`, `std::span`, custom layouts from `CustomTestLayouts.h`, `IntType`, `IntConfig`, and concepts that detect `operator[]` constraints.

Control flow: recursive iteration walks valid index spaces and compares `mdspan[indices]` results to direct `accessor().access(data_handle(), mapping()(indices...))`. Static assertions verify arity, index convertibility, nothrow index construction, and array/span overload constraints. The test covers standard layouts and custom layouts designed to catch incorrect index forwarding.

Dependencies: includes `<mdspan>`, `<array>`, `<cassert>`, `<span>`, `test_macros.h`, `../ConvertibleToIntegral.h`, and `../CustomTestLayouts.h`.

Integration points: anchors the core mdspan access path connecting indices, mapping, data handle, and accessor.

Risks: unchecked access assumes valid indices; bounds failures are covered by `at.pass.cpp` for C++26. The broad compile-time matrix can be sensitive to subtle overload-resolution changes.

Test/build signals: unsupported before C++23. Uses runtime assertions and compile-time constraint checks.
