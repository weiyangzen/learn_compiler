# Research: sources/llvm-project/libcxx/test/std/numerics/complex.number/cmplx.over/UDT_is_rejected.verify.cpp

## Purpose
This verify-mode test ensures `std::complex` non-member overloads reject user-defined types that are merely convertible to arithmetic types. It guards against overly permissive overload participation.

## Important APIs/Data Structures
Template `UDT<IntT>` defines a conversion operator to `IntT`. Global instances cover float, double, long double, int, and unsigned long conversions. Tested APIs are `std::real`, `std::imag`, `std::arg`, `std::norm`, `std::conj`, and `std::proj`.

## Control Flow
`main()` calls each tested complex helper with every `UDT` instance. Every call is annotated with `expected-error {{no matching function}}`, so the file is expected to fail compilation in controlled verify mode.

## Dependencies
The file includes `<complex>`, `<type_traits>`, and `<cassert>`. It relies on Clang verify diagnostics.

## Integration Points
This file belongs to libc++'s complex overload-resolution tests. It verifies the public `<complex>` API follows standard constraints for arithmetic overloads rather than accepting arbitrary convertibles.

## Risks
Diagnostic wording is part of the test expectation. If compiler overload messages change, annotations may need adjustment even if behavior is still correct.

## Test/Build Signals
Passing means all annotated calls are rejected. If any call compiles, a complex overload is accepting user-defined conversions too broadly.
