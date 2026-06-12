# Research: sources/llvm-project/libcxx/test/std/containers/views/mdspan/mdspan/at.pass.cpp

Purpose: tests C++26 `std::mdspan::at` overloads for checked multidimensional element access using variadic indices, `std::array`, and `std::span` index lists.

Important APIs/data structures: `std::mdspan`, `std::extents`, `std::dextents`, `std::array`, `std::span`, `construct_mapping`, `IntType`, `IntConfig`, `strict_cast_layout`, and `at_constraints`. The local `strict_cast_layout` verifies that `mdspan::at` performs index casting before invoking a mapping.

Control flow: `iterate` recursively visits all valid indices and compares `mdspan.at(...)` results with direct accessor and mapping access. `check_at_constraints` uses concepts to check accepted and rejected index argument forms. `test_layout` covers standard and custom layouts, rank mismatches, convertibility, nothrow construction, array/span overload constraints, and `CvIndex` const conversion behavior.

Dependencies: includes `<mdspan>`, `<array>`, `<cassert>`, `<span>`, `<vector>`, `assert_macros.h`, `../ConvertibleToIntegral.h`, and `../CustomTestLayouts.h`.

Integration points: connects mdspan bounds-checked access to mappings and accessors. It is important for C++26 conformance and for ensuring checked access rejects ill-formed index types at compile time.

Risks: exception coverage depends on configured exception support and is sensitive to standard-version availability. The custom strict layout is local scaffolding, so it only approximates one class of mapping behavior.

Test/build signals: gated with `REQUIRES: std-at-least-c++26`. Uses runtime assertions, compile-time constraint checks, and likely exception assertions for out-of-range access later in the file.
