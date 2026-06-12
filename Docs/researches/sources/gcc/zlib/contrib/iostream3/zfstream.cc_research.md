# Research: sources/gcc/zlib/contrib/iostream3/zfstream.cc

## Purpose
This file implements the modernized, standard-compliant gzip stream buffer and stream façade classes for C++ iostreams.

## Important APIs/Data Structures
- `gzfilebuf` implementation: constructor/destructor, `setcompression`, `open`, `attach`, `close`, `open_mode`, `showmanyc`, `underflow`, `overflow`, `setbuf`, `sync`, `enable_buffer`, `disable_buffer`.
- Stream façade implementations: `gzifstream` and `gzofstream` constructors plus `open`, `attach`, `close`.
- Internal members: `gzFile file`, `io_mode`, `own_fd`, `buffer`, `buffer_size`, `own_buffer`.
- Buffer size constants: `BIGBUFSIZE`, `SMALLBUFSIZE`.

## Control Flow
`open`/`attach` validate mode combinations, translate C++ open flags into zlib mode strings, call `gzopen`/`gzdopen`, and initialize buffering state. `underflow()` refills the get area from `gzread`; `overflow()` writes buffered output through `gzwrite`, or emits a single byte directly when the put area is intentionally disabled. `setbuf()` reconfigures between buffered, effectively unbuffered, or external-buffer modes, while `sync()` delegates flushing to `overflow(EOF)`.

Buffer ownership is managed explicitly: `enable_buffer()` allocates or reinitializes the internal buffer and sets get/put pointers, and `disable_buffer()` deletes owned storage while preserving whether the caller asked for no put buffer. The stream façade classes initialize themselves with the custom buffer and translate buffer open/close failures into `failbit`.

## Dependencies
- Includes `zfstream.h`, `<cstring>`, `<cstdio>`, and zlib `gz*` functions.
- Relies on standard `std::streambuf`/`std::istream`/`std::ostream` behavior.

## Integration Points
- Provides the implementation behind the `iostream3` public wrapper API.
- Bridges normal C++ stream usage to gzip-compressed file descriptors or file paths.
- Supports dynamic compression changes through `gzsetparams`.

## Risks
- Seeking, putback, and read/write dual-mode access are intentionally unsupported, so it is only a partial `basic_filebuf` substitute.
- The “unbuffered” mode still allocates a minimal get buffer, which is correct but may surprise callers expecting completely bufferless behavior.
- Error signaling relies on `gzwrite`/`gzread` return values without exposing detailed `gzerror` messages through the stream abstraction.

## Test/Build Signals
- The sibling `test.cc` provides direct smoke coverage for buffered/unbuffered operation, compression changes, and round-trip reading.
- Successful builds on gcc 3.x-era standard iostreams were an explicit project goal in the header comments.
