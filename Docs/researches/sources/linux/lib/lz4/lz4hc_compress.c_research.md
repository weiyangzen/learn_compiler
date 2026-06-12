# Research: sources/linux/lib/lz4/lz4hc_compress.c

## Purpose

This file implements LZ4 high-compression mode for the kernel. It produces standard LZ4 blocks but spends more CPU searching hash chains and evaluating overlapping candidate matches to improve compression ratio compared with the fast compressor.

## Important APIs and Data Structures

- Exported APIs: `LZ4_compress_HC`, `LZ4_resetStreamHC`, `LZ4_loadDictHC`, `LZ4_compress_HC_continue`, and `LZ4_saveDictHC`.
- Internal context: `LZ4HC_CCtx_internal` is accessed through `LZ4_streamHC_t` and contains `hashTable`, `chainTable`, `nextToUpdate`, `base`, `end`, `dictBase`, `dictLimit`, `lowLimit`, and `compressionLevel`.
- Match helpers: `LZ4HC_Insert()`, `LZ4HC_InsertAndFindBestMatch()`, and `LZ4HC_InsertAndGetWiderMatch()` maintain and search the hash chain.
- Encoding helper: `LZ4HC_encodeSequence()` writes literals, offset, and match length into the standard LZ4 sequence format.

## Control Flow

`LZ4_compress_HC()` calls `LZ4_compress_HC_extStateHC()`, which validates state alignment, initializes the HC context, and selects limited or unlimited output mode. `LZ4HC_compress_generic()` clamps the compression level, maps it to a maximum number of chain-search attempts, and scans the input for matches. For each match, it searches for better second and third matches, adjusts overlapping sequences, drops inferior matches, and emits one or more sequences through `LZ4HC_encodeSequence()`. Remaining bytes are emitted as the final literal run.

Streaming mode starts with `LZ4_resetStreamHC()` or lazy initialization, can preload a dictionary through `LZ4_loadDictHC()`, and uses `LZ4_compressHC_continue_generic()` to handle contiguous prefix blocks, external dictionary transitions, 2 GiB offset overflow renormalization, and overlapping source/dictionary memory. `LZ4_saveDictHC()` copies the trailing history to a safe buffer and rewrites context pointers so later blocks can continue referencing it.

## Dependencies

The file depends on `lz4defs.h` for LZ4 constants, byte types, `LZ4_count`, `LZ4_wildCopy`, endian writes, and output-limit directives. It includes kernel module, kernel, and string headers. Public HC stream structures and compression-level constants such as `LZ4HC_MAX_CLEVEL`, `LZ4HC_DEFAULT_CLEVEL`, and `LZ4_compressBound()` are provided by `<linux/lz4.h>` through `lz4defs.h`.

## Integration Points

The emitted block format is consumed by the same LZ4 decompression APIs as fast compression output. Exported HC symbols provide kernel users with one-shot and streaming high-compression support. Dictionary handling mirrors the fast compressor's 64 KiB history model but uses HC-specific hash and chain tables.

## Risks

The HC parser has more complex pointer motion than the fast compressor, especially in the second and third match search sections where overlapping matches are corrected or removed. Bugs can generate invalid offsets, skip input, or emit sequences that exceed output limits. State alignment is explicitly checked because the context stores pointer-sized data. Streaming mode must keep `base`, `dictBase`, `dictLimit`, `lowLimit`, and `nextToUpdate` consistent across external dictionary changes and saved dictionary buffers.

## Test and Build Signals

Build signals are the exported HC compressor symbols and `MODULE_DESCRIPTION("LZ4 HC compressor")`. Runtime tests should include round trips against `LZ4_decompress_safe`, multiple compression levels including out-of-range values, tiny inputs, output-limited failures, long repeated data that drives chain searches, external dictionary streaming, saved dictionary continuation, and inputs that force the match-overlap correction paths.
