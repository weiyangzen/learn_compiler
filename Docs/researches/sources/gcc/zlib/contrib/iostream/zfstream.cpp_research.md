# Research: sources/gcc/zlib/contrib/iostream/zfstream.cpp

## Purpose
This file implements the original legacy C++ stream-buffer wrappers around zlib `gz*` APIs, targeting pre-standard iostream environments.

## Important APIs/Data Structures
- `gzfilebuf` methods: constructor/destructor, `open`, `attach`, `close`, `setcompressionlevel`, `setcompressionstrategy`, `seekoff`, `underflow`, `overflow`, `sync`, `flushbuf`, `fillbuf`.
- `gzfilestream_common` methods: `attach`, `open`, `close`, `rdbuf`.
- Stream façade classes: `gzifstream`, `gzofstream`.
- Internal state: `gzFile file`, `mode`, `own_file_descriptor`, and inherited streambuf buffer pointers.

## Control Flow
Opening builds a mode string from legacy `ios` flags, appending `'9'` for output/appending so compression defaults to maximum. `underflow()` ensures a buffer exists, flushes pending output if necessary, and fills the get area from `gzread`; `overflow()` ensures output buffering is active and writes buffered data through `flushbuf()` when full. `sync()` flushes outstanding output, and `close()` calls `gzclose` after syncing.

The stream façade classes simply initialize `ios` with the custom buffer, then delegate open/attach/close operations to `gzfilestream_common`, which translates failures into `failbit|badbit`.

## Dependencies
- Includes the sibling header and depends on zlib's `gzopen`, `gzdopen`, `gzclose`, `gzread`, `gzwrite`, and `gzsetparams`.
- Relies on classic `<fstream.h>`/`ios` APIs and inherited `streambuf` helpers like `allocate()`, `base()`, `setg()`, and `setp()`.

## Integration Points
- Exposes gzip-compressed streams as `istream`/`ostream`-like objects for old C++ codebases.
- Supports both path-based opening and attaching to existing file descriptors.
- Provides manipulator hooks for dynamic compression-level and strategy changes.

## Risks
- `seekoff()` is stubbed to return `EOF`, so the wrapper advertises but does not support seeking.
- The implementation assumes old libstdc++ streambuf internals that are not portable to modern standard C++ libraries.
- Mode strings hard-code level `9` on output, which can surprise users and differs from later wrappers.

## Test/Build Signals
- The sibling `test.cpp` is the intended smoke test.
- Correct behavior is signaled by successful reads/writes and observable compression changes after `gzsetparams`.
- Failures surface through returned `NULL` buffers and stream state bits.
