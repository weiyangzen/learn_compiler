# Research: sources/gcc/zlib/contrib/iostream3/zfstream.h

## Purpose
This header declares the modern, standard-compliant gzip-enabled stream buffer and stream classes used by the `iostream3` contribution.

## Important APIs/Data Structures
- Core buffer class `gzfilebuf : public std::streambuf`.
- Stream façade classes `gzifstream` and `gzofstream`.
- Compression manipulator support via template `gzomanip2<T1,T2>`, `setcompression(gzofstream&, int, int)`, and the corresponding inserted-object helper.
- Public buffer operations: `setcompression`, `is_open`, `open`, `attach`, `close`.
- Protected streambuf overrides: `showmanyc`, `underflow`, `overflow`, `setbuf`, `sync`.

## Control Flow
The header defines the object model and documents intended behavior. `gzifstream` and `gzofstream` own an internal `gzfilebuf`, initialize the base stream with it, and expose `open`/`attach`/`close` methods that mirror standard file streams while forcing read-only or write-only modes. Compression manipulators route through `rdbuf()` to call `gzfilebuf::setcompression`.

## Dependencies
- Includes standard `<istream>`, `<ostream>`, and `zlib.h`.
- Implemented by `zfstream.cc`.

## Integration Points
- Presents gzip-compressed files as near-drop-in replacements for standard file streams.
- Allows applications to alter compression level/strategy with stream manipulator syntax.
- The buffer abstraction is designed for compatibility with standard C++ stream machinery like `pubsetbuf`.

## Risks
- The header explicitly documents unsupported capabilities: seeking, putback, and simultaneous read/write access.
- It aims for standard compliance but still depends on zlib's limited `gz*` semantics, so it cannot match full `basic_filebuf` behavior.

## Test/Build Signals
- The paired `test.cc` is the intended validation program.
- Successful use of standard stream calls like `getline` and `pubsetbuf` is part of the wrapper's compatibility claim.
