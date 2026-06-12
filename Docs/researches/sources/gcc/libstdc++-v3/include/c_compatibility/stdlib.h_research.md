# Research: sources/gcc/libstdc++-v3/include/c_compatibility/stdlib.h

## Purpose
This header exposes the C general-utilities API under `<stdlib.h>` while sourcing most behavior from `<cstdlib>`.

## Important APIs/Data Structures
In non-C++ mode or when `_GLIBCXX_INCLUDE_NEXT_C_HEADERS` is set it directly `#include_next`s the system `<stdlib.h>`. Otherwise it includes `<cstdlib>` and re-exports core functions like `abort`, `atexit`, `exit`, memory allocation, conversions, search/sort utilities, and environment/process helpers. In C++11+ it conditionally re-exports `at_quick_exit`, `quick_exit`, and `_Exit`. In hosted environments it also re-exports `div_t`, `ldiv_t`, and wide-character conversion helpers when the corresponding configuration macros are enabled.

## Control Flow
The wrapper chooses between pass-through and C++ adaptation first. On the C++ path it exposes a base set of functions unconditionally and a larger set only when `_GLIBCXX_HOSTED` is true. Additional exports are gated by macros such as `_GLIBCXX_HAVE_AT_QUICK_EXIT`, `_GLIBCXX_USE_C99_STDLIB`, `_GLIBCXX_HAVE_MBSTATE_T`, and `_GLIBCXX_USE_WCHAR_T`.

## Dependencies
Its direct dependency is `<cstdlib>` on the C++ path, with a possible `#include_next <stdlib.h>` on the pure C compatibility path.

## Integration Points
This header is one of the main C-compatibility front doors for libstdc++. It ties C header spelling to the C++ wrapper while respecting hosted/freestanding differences.

## Risks
The exported surface varies with hosted mode and several feature macros, so code portability depends on configuration. Process-control and conversion APIs also inherit the host C library's semantics, which differ across targets.

## Test/Build Signals
Compile tests should exercise both hosted and freestanding configurations where possible, and validate the conditional C++11/C99 additions. Runtime tests matter for conversion and process-control functions, but this wrapper itself is compile-time glue.
