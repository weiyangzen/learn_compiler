# Research: sources/linux/lib/zstd/compress/zstd_compress_literals.h

## Purpose
`zstd_compress_literals.h` exposes the internal literal-section compression API used by Zstd block compression code. It is a small boundary header that declares raw, RLE, and Huffman-capable literal encoders.

## Important APIs/data structures
The header declares `ZSTD_noCompressLiterals()`, `ZSTD_compressRleLiteralsBlock()`, and `ZSTD_compressLiterals()`. `ZSTD_compressLiterals()` takes source and destination buffers, a Huffman entropy workspace, previous and next `ZSTD_hufCTables_t` tables, compression strategy, literal-compression disable flag, an uncompressible-data suspicion flag, and BMI2 capability. Its comments document workspace alignment and size requirements: the entropy workspace must be 4-byte aligned and at least `HUF_WORKSPACE_SIZE`.

## Control flow
There is no executable control flow in the header beyond include guards. Its contract shapes the call flow in implementation files: callers can choose raw literal output, RLE literal output when all bytes are identical, or the full literal compression decision engine.

## Dependencies
The header includes `zstd_compress_internal.h`, primarily for `ZSTD_hufCTables_t`, `ZSTD_strategy`, `ZSTD_minGain()`, and internal scalar typedefs. That makes it a compression-private interface rather than a public Zstd API.

## Integration points
Normal block compression and superblock splitting use these declarations to encode literal sections. The table arguments connect the literal encoder to `ZSTD_compressedBlockState_t` entropy state, allowing block-to-block Huffman table reuse. The function signatures also align with external workspace management in the compression context.

## Risks
The RLE function has explicit preconditions rather than full runtime validation: all bytes in `src` must be identical and `dstCapacity >= 4`. Misusing it can produce invalid compressed data. The full compression API mutates `nextHuf`, so callers must pass the correct previous and next block entropy state and must handle error returns consistently.

## Test/build signals
Build success confirms that internal users agree on prototypes and type visibility. Runtime validation should cover all three declared encoders, workspace-size failures, table reuse across consecutive blocks, and the documented RLE preconditions.
