# Research: sources/gcc/libstdc++-v3/include/c_compatibility/stdint.h

## Purpose
This header adapts the C fixed-width integer header `<stdint.h>` for C++ use.

## Important APIs/Data Structures
For C++11 and later, it temporarily enables `__STDC_LIMIT_MACROS` and `__STDC_CONSTANT_MACROS` before including the next system `<stdint.h>`, then imports the fixed-width, least, fast, max, and pointer integer typedefs into `namespace std` when `_GLIBCXX_USE_C99_STDINT` is enabled.

## Control Flow
The file suppresses pedantic warnings around `#include_next`, includes `<bits/c++config.h>`, conditionally defines the temporary C macros, includes the next system `<stdint.h>`, then cleans the temporary macros up. In pre-C++11 mode it only includes the next system header if available.

## Dependencies
Direct dependencies are `<bits/c++config.h>` and the next system `<stdint.h>` when `_GLIBCXX_HAVE_STDINT_H` is true.

## Integration Points
This is the C++ compatibility bridge for code written against `<stdint.h>`. It also supports the rest of libstdc++ by ensuring the standard integer typedefs are available in `std` when configured.

## Risks
The visibility of constants and limit macros depends on the temporary macro toggles and host-header behavior. Typedef exposure changes with `_GLIBCXX_USE_C99_STDINT`, so consumers should not assume a fixed surface on every target.

## Test/Build Signals
Compile tests should validate both the macro exposure and the `std::int*_t` typedef imports in C++11+ modes. Cross-platform testing is important because host `<stdint.h>` implementations vary.
