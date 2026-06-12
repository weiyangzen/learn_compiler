# Research: sources/gcc/libstdc++-v3/include/bits/print.h

## Purpose
This header provides inline implementations for the C++23 `<print>` facility that targets C `FILE*` streams. It connects `std::format` output to stdio, handling buffered and unbuffered output strategies, platform-specific Unicode handling, and error translation to `system_error`.

## Important APIs/Data Structures
- Namespace `__format` contains `_File_sink`, an internal sink abstraction used to stream formatted characters directly or indirectly into a `FILE*`.
- There are three `_File_sink` variants selected by configuration:
- A glibc-specific direct-buffer sink that locks the file, verifies writability, accesses the stdio buffer directly, and flushes/refills as needed.
- A generic locking sink that buffers in `_Buf_sink<char>` and transfers chunks with `fwrite_unlocked` or `putc_unlocked`.
- A fallback wrapper that formats into `_Str_sink<char>` and writes the full string with `std::fwrite`.
- Public inline entry points are `vprint_nonunicode(FILE*, string_view, format_args)`, `vprint_nonunicode_buffered(...)`, `vprint_unicode(...)`, and `vprint_unicode_buffered(...)`.
- Error paths use `__throw_system_error` or, in the Windows terminal Unicode path, `_GLIBCXX_THROW_OR_ABORT(system_error(...))`.

## Control Flow
- `vprint_nonunicode` constructs a `_File_sink(__stream, false)` and streams formatted output into it via `std::vformat_to`.
- `vprint_nonunicode_buffered` formats into a temporary `_Str_sink<char>`, then writes the resulting span to the provided `FILE*` with `std::fwrite`. This explicitly fixes the defect where the stream parameter could otherwise be ignored.
- On non-Windows platforms, `vprint_unicode` simply aliases `vprint_nonunicode`, treating byte output as sufficient for terminal Unicode.
- On Windows, `vprint_unicode` formats into a string sink, then checks `__open_terminal(FILE*)`. If the destination is a terminal, it flushes the stream and calls `__write_to_terminal` with the formatted span; otherwise it falls back to `fwrite`.
- `vprint_unicode_buffered` selects the nonunicode-buffered path on non-Windows and the Unicode path on Windows.
- `_File_sink` destructors are part of the output pipeline. They flush remaining buffered data and optionally append a newline depending on how the sink was configured.

## Dependencies
- `<format>` provides formatting primitives and internal sink infrastructure.
- `<cstdio>` and `<cerrno>` provide stdio types/functions and errno-based error codes.
- `<bits/functexcept.h>` provides `__throw_system_error`.
- On Windows, `<system_error>` is additionally required for `system_error` construction.
- Build-time selection depends on `_GLIBCXX_USE_STDIO_LOCKING`, `_GLIBCXX_USE_GLIBC_STDIO_EXT`, and `__glibcxx_print`.

## Integration Points
- This header underlies the public `<print>` FILE-based APIs, while `ostream_print.h` handles ostream destinations.
- It integrates closely with stdio locking and buffering behavior, making C library capabilities a significant part of the implementation contract.
- The glibc path directly touches internal `FILE` buffer fields, so it is tightly coupled to supported libc internals.

## Risks
- The glibc-optimized sink depends on private stdio layout details such as `_IO_write_ptr` and `_IO_buf_end`. That is efficient but fragile across libc variations.
- Destructor-driven flushing means cancellation points and exceptional exits must be handled carefully; the code explicitly allows `noexcept(false)` to avoid forced-unwind termination.
- Windows Unicode output depends on private terminal helpers and distinct behavior for terminal versus non-terminal streams, which increases platform-specific maintenance cost.
- Direct stdio interaction has several error modes: unwritable stream, buffer allocation failure, short `fwrite`, flush failure, and illegal-byte-sequence terminal errors.

## Test/Build Signals
- The file is enabled only when `__glibcxx_print` is available, making C++23 print support the top-level build gate.
- Build configuration should exercise all three sink strategies where possible: glibc direct buffering, generic locked buffering, and no-lock fallback.
- Runtime validation should cover newline/no-newline behavior, buffered versus direct output, terminal versus file destinations on Windows, and error propagation as `system_error`.
