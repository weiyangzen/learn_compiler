# Research: sources/llvm-project/libcxx/src/include/ryu/ryu.h

## Purpose

`ryu.h` is the central internal include for libc++'s imported Ryu floating-point formatting support. It gathers charconv types, float/double Ryu declarations, fixed/scientific helpers, platform bit-scan support, and small dispatch wrappers used by `to_chars_floating_point.h`.

## Important APIs and Data Structures

- `_BitScanForward64()` and `_BitScanForward()` are non-MSVC inline adapters over `__builtin_ctzll()` and `__builtin_ctz()`.
- `_Floating_to_chars_ryu<_Floating>()` dispatches `float` to `__f2s_buffered_n()` and other floating types in this file's use to `__d2s_buffered_n()`.
- `_Floating_to_chars_scientific_precision()` normalizes precision and calls `__d2exp_buffered_n()`.
- `_Floating_to_chars_fixed_precision()` normalizes precision and calls `__d2fixed_buffered_n()`.
- `_LIBCPP_64_BIT` and `_LIBCPP_INTRINSIC128` are temporary platform macros for the Ryu header family.

## Control Flow

The header includes the Ryu declarations, defines platform shims, and exposes template wrappers. Precision wrappers apply C printf-compatible defaults for negative precision, reject extremely large values to avoid integer overflow, and then delegate to fixed or scientific Ryu implementation functions.

## Dependencies

It includes charconv format/result headers, `<__system_error/errc.h>`, `<cstdint>`, `<cstring>`, `<type_traits>`, `f2s.h`, `d2s.h`, and `d2fixed.h`. On MSVC it includes `<intrin.h>`. It depends on platform architecture macros to define `_LIBCPP_64_BIT`.

## Integration Points

`to_chars_floating_point.h` includes this file and uses its dispatchers for decimal shortest, fixed-precision, and scientific-precision conversion. Ryu arithmetic headers include it for shared declarations and platform macros. The functions integrate with libc++'s public `std::to_chars` overloads through internal wrappers rather than exposing Ryu names publicly.

## Risks

The generic `_Floating_to_chars_ryu()` treats non-float instantiations as double, so current callers must only instantiate it for supported `float` and `double` paths. The precision cap is intentionally defensive and slightly nonconforming for enormous precision values. Macro lifetimes are controlled by undefines at the end of the header; adding includes after those undefines can change platform behavior.

## Test and Build Signals

Build signals include successful inclusion across MSVC, clang, GCC, 32-bit, 64-bit, and wide platform variants. Test signals include precision overloads matching C formatting rules for negative precision, huge precision returning `value_too_large`, decimal shortest round trips, and fixed/scientific formatting for both float and double.
