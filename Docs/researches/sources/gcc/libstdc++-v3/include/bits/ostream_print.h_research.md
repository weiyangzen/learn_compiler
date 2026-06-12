# Research: sources/gcc/libstdc++-v3/include/bits/ostream_print.h

## Purpose
This header provides inline ostream-based implementations for C++23 print facilities that target `std::ostream`. It bridges `std::format` output into stream insertion semantics, with special handling for Windows terminal Unicode output.

## Important APIs/Data Structures
- `vprint_nonunicode(ostream&, string_view, format_args)` formats into a temporary `__format::_Str_sink<char>` and writes the resulting bytes to the stream with `std::__ostream_write`.
- `vprint_unicode(ostream&, string_view, format_args)` is the Unicode-aware variant. On non-Windows targets it aliases the non-Unicode path; on Windows it optionally routes output through terminal-specific Unicode writing hooks.
- `__format::_Str_sink<char>` is the transient formatting sink imported from `<format>`, used to capture the formatted byte sequence before stream emission.
- `_GLIBCXX_PRINT_INLINE_USED` is a build-time annotation macro used when inline print definitions must still be emitted distinctly.

## Control Flow
- Both entry points construct `ostream::sentry` before doing any formatting or output. If the stream is not ready, they return immediately.
- `vprint_nonunicode` formats the arguments according to the stream locale via `std::vformat_to(__buf.out(), __os.getloc(), ...)`, then writes the contiguous output buffer through `__ostream_write`.
- On Windows, `vprint_unicode` formats first, then asks `__open_terminal(streambuf*)` whether the stream buffer refers to a terminal. If so, it `pubsync()`s the stream buffer and calls `__write_to_terminal` with the formatted span.
- If terminal Unicode writing is unavailable or not applicable, the Windows path falls back to the same direct byte write used by the non-Unicode implementation.
- In all cases, forced unwinds are rethrown after setting `badbit`, while other exceptions are converted into `badbit` on the stream.

## Dependencies
- `<format>` provides `format_args`, `string_view`, `vformat_to`, and the internal formatting sinks.
- `<bits/requires_hosted.h>` and `__glibcxx_print` gate the code to hosted C++23 builds with print support.
- The header relies on `__ostream_write` from `bits/ostream_insert.h` and on iostream state/error machinery from `<ostream>`.
- Windows-specific behavior depends on opaque helper declarations `__open_terminal(streambuf*)` and `__write_to_terminal(void*, span<char>)`.

## Integration Points
- `<ostream>` includes this file for inline print support while the implementation remains header-defined.
- The functions are the ostream-facing counterparts to the FILE-based print helpers in `bits/print.h`.
- Locale-aware formatting through `__os.getloc()` means these functions integrate with the stream locale rather than using the C locale or a locale-free formatting path.

## Risks
- The Windows terminal branch depends on private terminal hooks and on `pubsync()` succeeding before direct terminal writes. Buffering inconsistencies there can desynchronize stream state from terminal output.
- The non-Windows implementation treats Unicode as ordinary byte output, which is correct for most terminals but still depends on the surrounding locale/encoding environment.
- Formatting into a temporary string sink means large outputs incur an intermediate buffer; future performance changes must preserve observable error handling and locale usage.

## Test/Build Signals
- The entire file is conditional on `__glibcxx_print`, making C++23 print support the primary build signal.
- Cross-platform validation matters: non-Windows builds should exercise locale-aware formatting to ostream, while Windows builds need terminal and non-terminal cases plus illegal-byte-sequence handling.
- `_GLIBCXX_NO_INLINE_PRINT` indicates there are build configurations that care about the symbol emission of these inline functions, so link-time behavior is part of the maintenance surface.
