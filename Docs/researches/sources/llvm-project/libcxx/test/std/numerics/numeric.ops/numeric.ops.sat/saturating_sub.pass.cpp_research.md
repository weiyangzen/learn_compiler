# Research: sources/llvm-project/libcxx/test/std/numerics/numeric.ops/numeric.ops.sat/saturating_sub.pass.cpp

## Purpose
C++26 conformance coverage for the checked/saturating arithmetic facility named by this file, including result type, noexcept, constraints, and boundary behavior.

## Important APIs/Data Structures
- Observed standard-library APIs: `std::numeric_limits`, `std::same_as`, `std::saturating_sub`.
- Primary includes: `cassert`, `concepts`, `limits`, `numeric`, `test_macros.h`.
- Uses `test_macros.h` for dialect feature gates, constexpr-test macros, and implementation configuration probes.
- Relies on `std::numeric_limits` to cover type minima, maxima, and representability boundaries.
- `std::numeric_limits` supplies type-specific minima and maxima for boundary cases.

## Control Flow
- Entrypoints/helper calls visible in the file: `main`, `test`, `test_signed`, `test_unsigned`.
- The file combines 46 runtime assertion sites with 3 compile-time assertion sites.
- The top-level test function is also evaluated in a `static_assert`, so constexpr behavior is part of the signal.
- `main` invokes helper templates that build fixed inputs, call the numeric algorithm or arithmetic function, and validate returned values and output ranges.

## Dependencies
- Depends on the libc++ test runner compiling and executing this `.pass.cpp` file.
- Local test-support headers: `test_macros.h`.
- Standard headers under direct test/support: `<cassert>`, `<concepts>`, `<limits>`, `<numeric>`.
- Located under libc++ standard numerics tests, so it integrates with the LLVM lit/libc++ conformance suite for that subclause.

## Integration Points
- Connects `std::saturating_sub` to arithmetic utility coverage in `<numeric>`, especially constraints and boundary semantics that are easy to regress in templates.
- The file complements neighboring positive, negative, compile-only, or assertion tests for the same facility.

## Risks
- Boundary-value arithmetic risks include overflow, sign conversion mistakes, and incorrect common-type selection.

## Test/Build Signals
- Lit directives: `REQUIRES: std-at-least-c++26`.
- Expected signal: file compiles and `main` returns zero after all assertions pass.
- A `static_assert(test())` path verifies constant-evaluation support in eligible language modes.
- Requires C++26 mode because the tested saturating arithmetic APIs are new there.

## Source Notes
- `REQUIRES: std-at-least-c++26`
- `<numeric>`
- `template<class T>`
- `constexpr T saturating_sub(T x, T y) noexcept;                     // freestanding`
- `clang-format off`
- `Limit values (-1, 0, 1, min, max)`
- `No saturation (no limit values)`
- `Saturation (no limit values)`
