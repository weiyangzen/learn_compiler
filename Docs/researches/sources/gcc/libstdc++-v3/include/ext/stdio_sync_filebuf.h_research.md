# Research: sources/gcc/libstdc++-v3/include/ext/stdio_sync_filebuf.h

## Purpose
This header implements a stream buffer that talks directly to a C `FILE*` without the full buffering strategy of `basic_filebuf`. It is a synchronous wrapper around stdio primitives for input, output, flushing, and seeking.

## Important APIs/data structures
- `template<typename _CharT, typename _Traits> class stdio_sync_filebuf`
- Core protected hooks overriding `underflow`, `uflow`, `pbackfail`, `xsgetn`, `overflow`, `xsputn`, `sync`, `seekoff`, and `seekpos`.
- Internal state: `_M_file` and `_M_unget_buf`.
- Specializations of `syncgetc`, `syncungetc`, `syncputc`, `xsgetn`, and `xsputn` for `char` and optionally `wchar_t`.

## Control flow
Reads call `syncgetc` and optionally push the character back via `syncungetc` for `underflow`. `uflow` records the fetched character so `pbackfail` can honor `sungetc`-style unget requests. Writes route through `syncputc` or bulk `xsputn`, and `overflow(eof)` is treated as a flush. Seeking maps `ios_base::seekdir` to stdio `SEEK_*` calls with optional large-file variants.

## Dependencies
It depends on `<streambuf>`, `<cstdio>`, `bits/c++io.h`, and wide-character C APIs when `_GLIBCXX_USE_WCHAR_T` is enabled. Move support uses `bits/move.h`.

## Integration points
This class slots under iostreams that need to operate on an existing `FILE*` while staying synchronized with stdio semantics. Unlike `stdio_filebuf`, it does not wrap descriptors or use `basic_filebuf` internals.

## Risks
Pushback semantics depend on `_M_unget_buf` tracking only the last fetched character, so edge cases around repeated unget/putback operations are easy to get wrong. Because it relies on stdio directly, mixing it with separate direct `FILE*` operations can desynchronize expectations at the application level.

## Test/build signals
Tests should cover single-char and bulk reads/writes, unget/putback behavior, flush-on-overflow, seek correctness, and `wchar_t` specialization when enabled. Extern-template declarations at the bottom are a build-time signal that libstdc++ expects explicit instantiation support for common character types.
