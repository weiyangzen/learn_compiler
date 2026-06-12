# Research: sources/gcc/zlib/contrib/infback9/infback9.h

## Purpose
This header exposes the public entry points for the unsupported deflate64 back-inflate implementation.

## Important APIs/Data Structures
- Declarations:
  - `inflateBack9`
  - `inflateBack9End`
  - `inflateBack9Init_`
  - macro wrapper `inflateBack9Init`
- Uses `z_stream`, `in_func`, and `out_func` from `zlib.h`.
- Documents the requirement for a 64 KiB caller-provided window.

## Control Flow
The header itself defines no executable flow, but it describes usage parity with `inflateBack()`: initialize with `inflateBack9Init`, call `inflateBack9` with input/output callbacks, then clean up with `inflateBack9End`.

## Dependencies
- Requires `zlib.h` to be included first.
- Paired with `infback9.c`, `inftree9.c`, `inffix9.h`, and `inflate9.h`.
- Uses zlib internal types, making it more coupled than ordinary public headers.

## Integration Points
- Lets callers add method-9/deflate64 decoding while keeping the callback structure of `inflateBack`.
- Wraps version/size checking in the `inflateBack9Init` macro just like zlib's public init macros.

## Risks
- The header warns directly that the patches are unsupported and unsuitable as a stable application API.
- The note about 16-bit `int` affecting the out-callback length argument indicates portability edge cases.
- Because it requires `zlib.h` plus internal implementation files, consumers can easily misconfigure the build.

## Test/Build Signals
- Successful inclusion depends on `zlib.h` being present before this header.
- Correct initialization is signaled through the `inflateBack9Init` macro's version/size wrapper.
- Functional validation must come from streaming decode tests, not header-only checks.
