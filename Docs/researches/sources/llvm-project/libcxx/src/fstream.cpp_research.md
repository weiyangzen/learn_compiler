# Research: sources/llvm-project/libcxx/src/fstream.cpp

## Purpose
This file contains the out-of-line Windows helper that exposes a native handle from a C `FILE*` used by `basic_filebuf`. On non-Windows builds it contributes only namespace scaffolding and no functional code.

## Important APIs and Data Structures
The only functional API is `_LIBCPP_EXPORTED_FROM_ABI void* __filebuf_windows_native_handle(FILE* __file) noexcept`. It statically asserts that `HANDLE` is represented as `void*`, matching `basic_filebuf` expectations.

## Control Flow
On Windows, the helper calls `fileno(__file)`, then `_get_osfhandle` to retrieve the underlying CRT OS handle. If `_get_osfhandle` returns `-1`, the function returns `nullptr`; otherwise it reinterprets the handle as `void*`.

## Dependencies
The file depends on `<cstdio>`, `<fstream>`, libc++ config, and on Windows `<io.h>` and `<windows.h>`. The implementation relies on the Microsoft CRT file descriptor to OS handle bridge.

## Integration Points
This is part of the ABI surface behind `std::basic_filebuf::native_handle`-style support on Windows. It must match the handle representation and ownership assumptions used in `<fstream>` internals; it does not close or duplicate the handle.

## Risks
The helper assumes `FILE*` is valid and that the CRT descriptor maps to a Windows handle. It returns a borrowed native handle, so callers must not assume ownership. The implementation is Windows-only, so code using this symbol must be conditionally compiled or linked.

## Test and Build Signals
Build tests should ensure the symbol is exported on Windows and absent or unused elsewhere. Runtime tests should open files through fstream/filebuf, retrieve the native handle, validate non-null for valid files, and validate failure behavior for invalid descriptors.
