# Research: sources/gcc/zlib/contrib/iostream2/zstream.h

## Purpose
This header implements an alternative C++ wrapper layer around zlib using direct `gzFile` operations plus `istrstream`/`ostrstream`-style helpers instead of custom `streambuf` subclasses.

## Important APIs/Data Structures
- Lightweight input wrapper `izstream` with `open`, `close`, `read`, `error`, and `fp`.
- Lightweight output wrapper `ozstream` with `open`, `close`, `write`, `flush`, `error`, `fp`, `os`, and `os_flush`.
- Helper class `zstringlen` encodes/decodes string lengths with a one-byte fast path and extended `size_t` form.
- Template operators/functions:
  - binary `read(...)`/`write(...)`
  - `operator>` for binary extraction
  - `operator<` for binary insertion
  - `operator<<` for formatted text output through an internal `ostrstream`
  - `read_string(...)`

## Control Flow
`izstream` and `ozstream` wrap `gzopen`/`gzdopen` and `gzclose` directly, with Windows-specific binary-mode normalization for `FILE*` handles. Binary operators read or write raw object bytes directly through `gzread`/`gzwrite`, while string helpers prefix strings with a length encoded by `zstringlen`.

For formatted text output, `ozstream` buffers through an `ostrstream`; `os_flush()` writes accumulated bytes to the gzip stream and rebuilds a fresh `ostrstream` while preserving formatting flags. `close()` implicitly flushes any outstanding formatted bytes before closing the gzip handle.

## Dependencies
- Includes `strstream.h`, `string.h`, `stdio.h`, and `zlib.h`.
- Depends on obsolete C++ `ostrstream`/`istrstream` facilities.
- Uses platform-specific `_WIN32` binary-mode support via `setmode`.

## Integration Points
- Offers a compact wrapper API suitable for applications that want binary record I/O plus optional formatted text generation.
- Bridges directly to `gzFile` rather than trying to mimic standard streambuf contracts.
- The sibling `zstream_test.cpp` exercises the binary and formatted interfaces.

## Risks
- `close()` calls `gzclose(m_fp)` even when `m_fp` may be null if the object was never opened, so callers rely on zlib tolerating that or on disciplined usage.
- Raw template binary I/O assumes trivially copyable object layouts and endianness compatibility.
- `strstream` is deprecated/removed in modern C++, making long-term portability poor.

## Test/Build Signals
- `zstream_test.cpp` is the documented usage example and smoke test.
- Successful read/write of strings with `zstringlen` is a practical interoperability signal for this wrapper.
- Flush behavior is observable via the explicit `flush()` and `close()` paths.
