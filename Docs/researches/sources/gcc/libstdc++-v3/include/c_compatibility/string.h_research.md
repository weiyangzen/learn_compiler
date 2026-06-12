# Research: sources/gcc/libstdc++-v3/include/c_compatibility/string.h

## Purpose
This header recreates the C string/memory API under the `<string.h>` name by forwarding through `<cstring>`.

## Important APIs/Data Structures
Under `_GLIBCXX_NAMESPACE_C` it re-exports the usual memory and string operations such as `memcpy`, `memcmp`, `strcpy`, `strcmp`, `strerror`, and `strlen`. `strtok` is only re-exported when `_GLIBCXX_HOSTED` is true or the language mode is `__cplusplus <= 202302L`.

## Control Flow
The implementation is an include of `<cstring>` followed by a `using` block. One branch around `strtok` makes the exported set conditional on hosted mode or pre-post-2023 language levels.

## Dependencies
Its direct dependency is `<cstring>`.

## Integration Points
This is the C compatibility entry point for C++ code that expects the `<string.h>` API surface.

## Risks
The conditional `strtok` exposure means the header's visible names can change with standard mode and hosted configuration. Because the wrapper only remaps names, all semantics and thread-safety limitations remain those of the underlying C library functions.

## Test/Build Signals
Compile tests should validate the ordinary string functions and also cover the `strtok` branch in multiple language modes.
