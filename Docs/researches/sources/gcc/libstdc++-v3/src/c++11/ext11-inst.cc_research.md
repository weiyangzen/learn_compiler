# Research: sources/gcc/libstdc++-v3/src/c++11/ext11-inst.cc

## Purpose
This file explicitly instantiates GNU extension file-buffer types for the C++11 library build. It covers both buffered and synchronized stdio-backed filebuf adapters.

## Important APIs/Data Structures
The instantiated classes are `__gnu_cxx::stdio_filebuf<char>`, `__gnu_cxx::stdio_sync_filebuf<char>`, and their `wchar_t` variants when wide-character support is enabled. No additional functions are defined.

## Control Flow
There is no runtime control flow. The translation unit simply asks the compiler to emit concrete class instantiations for the extension templates.

## Dependencies
It includes `<ext/stdio_filebuf.h>` and `<ext/stdio_sync_filebuf.h>`. Wide-character instantiations are gated by `_GLIBCXX_USE_WCHAR_T`.

## Integration Points
The emitted symbols support GNU extension code that adapts C `FILE*` or file descriptors to streambuf-based C++ I/O. These classes integrate with standard stream infrastructure but live in `__gnu_cxx`.

## Risks
This is low-risk code mechanically, but missing instantiations would show up as link failures for extension users. Wide-character support remains configuration-dependent.

## Test/Build Signals
Successful linkage of code using `stdio_filebuf` or `stdio_sync_filebuf` is the primary build signal. Runtime smoke tests should confirm read/write interop with stdio-backed streams for both narrow and wide characters where supported.
