# Research: sources/gcc/libstdc++-v3/include/ext/stdio_filebuf.h

## Purpose
This GNU extension adapts POSIX file descriptors and C `FILE*` handles into `std::basic_filebuf` objects. It gives iostream code a bridge to lower-level C/POSIX resources.

## Important APIs/data structures
- `template<typename _CharT, typename _Traits> class stdio_filebuf`
- Constructors for deferred init, open file descriptor, and open `FILE*`.
- Accessors `fd()` and `file()` expose the wrapped underlying resource.
- Move operations and `swap` are provided in C++11 and later.

## Control flow
The fd/FILE constructors call `this->_M_file.sys_open(...)`. If the base file object reports open, they initialize filebuf internals: mode, internal buffer size, buffer allocation, reading/writing flags, and active buffer pointers. Destruction itself is trivial because ownership semantics are delegated to the underlying `basic_filebuf` machinery: fd-backed instances auto-close, `FILE*`-backed ones do not.

## Dependencies
It depends only on `<fstream>` and hosted libstdc++ internals already embedded in `std::basic_filebuf`, especially the protected `_M_file`, `_M_mode`, and buffer-management members.

## Integration points
This class is meant to drop into standard stream code anywhere a `basic_filebuf` is usable, while preserving access to the original C or POSIX handle. It integrates directly with system-level code that already owns a descriptor or `FILE*`.

## Risks
The class reaches into `basic_filebuf` protected internals, so it is tightly bound to libstdc++ implementation details. Users can also mutate the underlying descriptor or `FILE*` out-of-band after retrieving it via `fd()` or `file()`, and the library cannot track those side effects.

## Test/build signals
Important tests are construction from descriptors and `FILE*`, correct close semantics for fd vs. FILE ownership, read/write buffering through inherited stream interfaces, and move/swap behavior. Build compatibility depends on the expected internal layout of `basic_filebuf` remaining stable.
