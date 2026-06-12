# Research: sources/gcc/libstdc++-v3/include/c_compatibility/inttypes.h

## Purpose
This header provides the C integer-format and integer-conversion surface under the `<inttypes.h>` name for C++ code.

## Important APIs/Data Structures
For C++11 and later it temporarily enables `__STDC_FORMAT_MACROS` before including the next system `<inttypes.h>`, then re-exports `imaxdiv_t`, `imaxabs`, `imaxdiv`, `strtoimax`, and `strtoumax` into `std`. Wide-character conversions `wcstoimax` and `wcstoumax` are also exposed when both wide-character and C99 support macros are enabled.

## Control Flow
The wrapper suppresses pedantic diagnostics around `#include_next`, pulls in `<bits/c++config.h>`, conditionally defines `__STDC_FORMAT_MACROS`, includes the next system header, and then cleans the temporary macro up. If `_GLIBCXX_USE_C99_INTTYPES` is set, it adds the namespace imports; otherwise it behaves mostly as a pass-through.

## Dependencies
Direct dependencies are `<bits/c++config.h>` and the next system `<inttypes.h>` when `_GLIBCXX_HAVE_INTTYPES_H` is true.

## Integration Points
This is the C++ compatibility entry point for code that expects C99 integer formatting and conversion APIs under the C header name.

## Risks
The macro dance around `__STDC_FORMAT_MACROS` is necessary for some C libraries, but it can expose host differences in macro-based format support. Availability of wide-character conversions depends on both `_GLIBCXX_USE_WCHAR_T` and `_GLIBCXX_USE_C99_INTTYPES_WCHAR_T`.

## Test/Build Signals
Important signals are successful inclusion in C++11+ mode and visibility of both conversion functions and formatting macros from the next system header. Cross-platform compile tests are valuable because host `<inttypes.h>` behavior varies.
