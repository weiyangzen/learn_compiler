# Research: sources/gcc/libstdc++-v3/include/c_compatibility/stdbit.h

## Purpose
This header implements the C23 `<stdbit.h>` API by mapping it onto C++ bit-utility facilities.

## Important APIs/Data Structures
It requests `__cpp_lib_stdbit_h` from `<bits/version.h>`, includes `<bit>`, defines `__STDC_VERSION_STDBIT_H__` and the three `__STDC_ENDIAN_*__` macros, and then provides a large family of templates and overloads: `stdc_leading_zeros`, `stdc_leading_ones`, `stdc_trailing_zeros`, `stdc_trailing_ones`, `stdc_first_leading_zero`, `stdc_first_leading_one`, `stdc_first_trailing_zero`, `stdc_first_trailing_one`, `stdc_count_zeros`, `stdc_count_ones`, `stdc_has_single_bit`, `stdc_bit_width`, `stdc_bit_floor`, and `stdc_bit_ceil`, each with typed `_uc`, `_us`, `_ui`, `_ul`, and `_ull` forwarding overloads.

## Control Flow
The header defines `__glibcxx_want_stdbit_h`, includes `version.h`, and only becomes active when `__cpp_lib_stdbit_h` is available. The generic implementations live in `__gnu_cxx` with `static_assert(std::__unsigned_integer<_Tp>)` guards, then a macro `_GLIBCXX_STDBIT_FUNC` re-exports both the generic and typed wrappers into the final surface. Most functions forward directly to `<bit>` primitives, while `stdc_first_*` and `stdc_bit_ceil` implement the C wording explicitly; `stdc_bit_ceil` returns zero on overflow-to-unrepresentable cases rather than mirroring raw `std::bit_ceil` behavior.

## Dependencies
Direct dependencies are `<bits/version.h>` and `<bit>`. The implementation also relies on internal traits such as `std::__unsigned_integer` and `__gnu_cxx::__int_traits`.

## Integration Points
This header is a public compatibility facade layered on top of both `version.h` feature detection and C++20/26 bit operations. It translates C23 bit names into libstdc++ internals and standard C++ utilities.

## Risks
The API is unsigned-only by design, enforced through `static_assert`, so accidental signed use fails at compile time. Overflow behavior for `stdc_bit_ceil` intentionally differs from plain `std::bit_ceil`, which is correct for C but easy to misunderstand. Because the implementation depends on internal traits and compiler endianness macros, portability is tied closely to libstdc++ configuration quality.

## Test/Build Signals
Key signals are successful header exposure in C++26-capable builds, compile-time rejection of signed arguments, and unit tests that check the edge cases for all-zero, all-one, and overflow inputs. Endianness macro values should also be validated on multiple targets.
