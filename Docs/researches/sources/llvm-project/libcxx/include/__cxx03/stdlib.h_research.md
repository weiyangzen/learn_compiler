# Research: sources/llvm-project/libcxx/include/__cxx03/stdlib.h

## Purpose
This C++03 libc++ wrapper exposes the platform `<stdlib.h>` while repairing C++ overloads for selected C library functions. It also supports the special `__need_malloc_and_calloc` include mode by forwarding directly to the next system header.

## Important APIs/Data Structures
The header forwards the C API synopsis for allocation, conversions, process control, searching/sorting, multibyte conversion, `abs`, and `div` families. In C++ mode it defines inline overloads for `abs(long)`, `abs(long long)`, floating `abs`, and `div(long, long)`/`div(long long, long long)` where the C runtime does not already provide them.

## Control Flow
Preprocessor flow first handles `__need_malloc_and_calloc`, then uses the normal include guard. It includes libc++ configuration, includes the next `<stdlib.h>` when available, undefines macro forms of `abs`/`div` names, and installs inline overloads inside `extern "C++"`.

## Dependencies
It depends on `<__cxx03/__config>`, the platform `<stdlib.h>`, compiler builtins for absolute value, and libc types such as `ldiv_t` and `lldiv_t`.

## Integration Points
This is used by libc++ C++03 compatibility headers and by user includes that need C declarations plus C++ overload resolution.

## Risks
Platform conditions are delicate: MSVCRT and FreeBSD long-long support intentionally suppress some overloads. Macro cleanup must happen before overload declarations.

## Test/Build Signals
Compile checks should cover C++ overload resolution for integer and floating `abs`, `div` overloads, MSVCRT configuration, and include-next behavior.
