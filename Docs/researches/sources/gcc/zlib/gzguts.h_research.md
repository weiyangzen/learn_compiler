# Research: sources/gcc/zlib/gzguts.h

## Purpose
This internal header centralizes the private definitions used by all `gz*` implementation files. It standardizes platform shims, visibility macros, buffer sizing, mode constants, and the full `gz_state` structure that backs the opaque `gzFile` handle.

## Important APIs/Data Structures
- `gz_state` is the core internal object and embeds the exposed `gzFile_s` fields, file descriptor, path, buffers, mode flags, seek bookkeeping, error state, and an in-place `z_stream`.
- Constants such as `GZ_READ`, `GZ_WRITE`, `LOOK`, `COPY`, `GZIP`, and `GZBUFSIZE` define the state machine vocabulary shared by `gzlib.c`, `gzread.c`, and `gzwrite.c`.
- `gz_error()` and `gz_intmax()` are shared internal helpers declared here.
- Feature macros cover hidden visibility, large-file entry points, `vsnprintf` portability, wide-character Windows opens, and platform-specific `open`/`read`/`write` selection.

## Control Flow
As a header it contains no executable flow, but it shapes all `gz*` control flow by defining the valid modes, how transparent reads are represented, and how pending seeks, EOF, and errors are stored across calls.

## Dependencies
- Public `zlib.h` plus standard C headers for strings, allocation, limits, file control, and optional platform I/O headers.
- Several branches depend on build macros like `_LARGEFILE64_SOURCE`, `_WIN32`, `UNDER_CE`, `NO_GZCOMPRESS`, `NO_STRERROR`, and `HAVE_VSNPRINTF`.

## Integration Points
This header is the glue between all gzip convenience-file implementations. It is intentionally private: applications should use `zlib.h`, while `gzlib.c`, `gzread.c`, `gzwrite.c`, and `gzclose.c` share `gz_state` and helper declarations through this file.

## Risks
- ABI coupling is high: any change to `gz_state` must remain consistent across all `gz*` translation units.
- Portability logic is dense and spans multiple legacy environments, so small macro changes can silently alter binary/text mode, large-file behavior, or error formatting.
- Because `gzFile` opacity is implemented by casting to `gz_state`, misuse from outside the library can easily lead to undefined behavior.

## Test/Build Signals
- The file declares compatibility fallbacks for `gzopen64`, `gzseek64`, and related APIs when building without large-file support.
- Buffer-size comments and `GT_OFF(x)` overflow guidance are build-time signals for the assumptions the `gz*` implementation makes.
