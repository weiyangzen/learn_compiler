# Research: sources/gcc/zlib/contrib/iostream/zfstream.h

## Purpose
This header declares the original legacy gzip-enabled C++ stream classes and their manipulators.

## Important APIs/Data Structures
- `gzfilebuf` with `open`, `attach`, `close`, `setcompressionlevel`, `setcompressionstrategy`, `is_open`, `seekoff`, `sync`, `underflow`, `overflow`.
- `gzfilestream_common`, `gzifstream`, `gzofstream`.
- Template manipulator helper `gzomanip<T>` and insertion overload for `gzofstream`.
- Convenience functions `setcompressionlevel` and `setcompressionstrategy` in both direct and manipulator forms.

## Control Flow
The header primarily defines type relationships: `gzifstream` and `gzofstream` inherit from a shared buffer-owning common base, and compression manipulators forward through `rdbuf()` to mutate the underlying `gzfilebuf`. Runtime flow is implemented in `zfstream.cpp`.

## Dependencies
- Includes `<fstream.h>` and `zlib.h`.
- Depends on legacy `streambuf`, `ios`, `istream`, and `ostream` class layouts.

## Integration Points
- Lets older C++ applications treat gzip files like streams while still exposing zlib-specific compression controls.
- Supports both direct method calls and ostream-style manipulators for parameter changes.

## Risks
- The interface is tightly bound to obsolete pre-standard iostream headers and may not compile on modern standard libraries.
- The declaration of `seekoff` suggests partial filebuf compatibility even though the implementation does not provide seeking.

## Test/Build Signals
- The paired implementation and `test.cpp` provide the effective validation surface.
- Successful compilation against a compatible old iostream environment is itself a meaningful compatibility signal.
