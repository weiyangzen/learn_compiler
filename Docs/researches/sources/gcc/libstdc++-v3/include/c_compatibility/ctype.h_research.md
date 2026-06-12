# Research: sources/gcc/libstdc++-v3/include/c_compatibility/ctype.h

## Purpose
This header provides the C spelling `<ctype.h>` while sourcing its implementation from the C++ wrapper `<cctype>`.

## Important APIs/Data Structures
The important surface is a set of global `using` declarations under `_GLIBCXX_NAMESPACE_C`, including `isalnum`, `isalpha`, `iscntrl`, `isdigit`, `isgraph`, `islower`, `isprint`, `ispunct`, `isspace`, `isupper`, `isxdigit`, `tolower`, and `toupper`.

## Control Flow
The file includes `<cctype>`, and if `_GLIBCXX_NAMESPACE_C` is enabled it re-exports the C classification and case-conversion functions from `std` into the compatibility namespace expected by C headers.

## Dependencies
The direct dependency is `<cctype>`.

## Integration Points
Any C++ source that includes `<ctype.h>` uses this file to map libstdc++'s `<cctype>` names back to the conventional C header surface.

## Risks
The wrapper is thin, so semantic differences come from `<cctype>` and the active locale rules underneath it. Namespace remapping depends on `_GLIBCXX_NAMESPACE_C` being configured the way the surrounding headers expect.

## Test/Build Signals
Compile tests should verify the C names are visible after including `<ctype.h>`. Runtime behavior is inherited from the underlying C library character classification functions.
