# Research: sources/linux/fs/cramfs/internal.h

## Purpose
This private header declares the decompression functions shared between CramFS filesystem code and its zlib wrapper.

## Important APIs/Data Structures
- `cramfs_uncompress_block()` decompresses one compressed data block.
- `cramfs_uncompress_init()` initializes shared decompression state.
- `cramfs_uncompress_exit()` tears down shared decompression state.

## Control Flow
There is no control flow in the header. `inode.c` calls init/exit during module registration and block decompression during folio reads.

## Dependencies
The declarations correspond to functions implemented in `uncompress.c`.

## Integration Points
This header is included by both `inode.c` and `uncompress.c`, keeping decompression symbols private to the CramFS implementation rather than exposing them through global public headers.

## Risks
The header is intentionally tiny; signature changes must be applied consistently to both implementation and callers. The decompressor is single-stream, so callers must keep serialization assumptions aligned with `inode.c`.

## Test/Build Signals
Successful CramFS build proves signatures match. Runtime signals are successful compressed file reads and clean module init/exit.
