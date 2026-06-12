# Research: sources/gcc/zlib/inffast.h

## Purpose
This private header declares the optimized `inflate_fast()` entry point so the main inflate engines can call it without exposing the symbol as part of the public zlib API.

## Important APIs/Data Structures
- It declares `void ZLIB_INTERNAL inflate_fast(z_streamp strm, unsigned start);`.
- The `ZLIB_INTERNAL` visibility annotation keeps the symbol internal when supported.

## Control Flow
There is no executable flow. The header exists solely to bind callers in `inflate.c` and `infback.c` to the fast decode implementation.

## Dependencies
- It relies on `z_streamp` and `ZLIB_INTERNAL` being available through preceding internal includes in the translation units that use it.

## Integration Points
This header is the small seam between the general inflate state machines and the optimized decoder loop in `inffast.c`.

## Risks
- Because the prototype is private, any signature drift between declaration and implementation would only be caught inside the zlib build.
- Consumers must already understand the `start` argument convention; the header itself does not document it.

## Test/Build Signals
- The file's minimalism is itself the signal: it is a private build-time declaration, not an application header.
