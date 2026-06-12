# Research: sources/gcc/libstdc++-v3/include/c_compatibility/stdarg.h

## Purpose
This header preserves the C spelling `<stdarg.h>` for C++ and exposes the variadic argument-list type from the C++ wrapper.

## Important APIs/Data Structures
Its only explicit re-export is `va_list` under `_GLIBCXX_NAMESPACE_C`.

## Control Flow
The file includes `<cstdarg>` and conditionally imports `std::va_list` into the compatibility namespace.

## Dependencies
Its direct dependency is `<cstdarg>`.

## Integration Points
C++ code including `<stdarg.h>` uses this wrapper to obtain the C++ variadic type surface.

## Risks
Macro-based variadic operations are defined by `<cstdarg>` and the compiler, not by this file. The wrapper does not attempt to expose or alter those macros.

## Test/Build Signals
Compile tests should confirm `va_list` is visible after inclusion and can be passed to APIs expecting the standard variadic type.
