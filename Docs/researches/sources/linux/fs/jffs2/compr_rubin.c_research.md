# Research: sources/linux/fs/jffs2/compr_rubin.c

## Purpose
Implements legacy Rubin arithmetic-style JFFS2 compression support, including dynamic Rubin compression and Rubin/MIPS decompression compatibility.

## Important APIs/data structures
- `struct pushpull` abstracts bit-level input/output over byte buffers.
- `struct rubin_state` holds arithmetic coder state, probability tables, and push/pull state.
- `rubin_do_compress()` and `rubin_do_decompress()` implement the common coder.
- `jffs2_dynrubin_compress()` stores an eight-byte probability header before compressed data.
- `jffs2_rubinmips_comp` and `jffs2_dynrubin_comp` register legacy compression ids and callbacks.

## Control flow
Encoding pushes bits through `encode()` for each bit of each byte and appends register drain bits in `end_rubin()`. Dynamic Rubin builds a histogram over the source, derives per-bit probabilities, stores them in the output header, then compresses the payload. Decompression initializes the arithmetic decoder and reconstructs bytes bit by bit. Rubin/MIPS has compression compiled out and is registered as decompress-only.

## Dependencies
- Uses kernel string/types/errno helpers and `<linux/jffs2.h>` ids.
- Depends on `compr.h` registration.
- Controlled by `CONFIG_JFFS2_RUBIN` in `compr.h`, with macros in `compr.h` disabling Rubin compression by default for backward-compatible decompression use.

## Integration points
- Registered during `jffs2_compressors_init()` after rtime and before LZO.
- Provides decompression for old on-flash Rubin nodes.
- May participate in compression only if the disabled macros/configuration allow dynamic Rubin compression.

## Risks
- The registered `compr` ids appear counterintuitive: `rubinmips` uses `JFFS2_COMPR_DYNRUBIN` while `dynrubin` uses `JFFS2_COMPR_RUBINMIPS`; compatibility constraints make this easy to break.
- Bitstream functions have limited input validation and depend heavily on raw node CRC validation before use.
- Dynamic probability calculation divides by `mysrclen`; callers should not pass zero-length data to this backend.

## Test/build signals
- Compile with `CONFIG_JFFS2_RUBIN` to include real init/exit functions.
- Regression coverage should include reading legacy Rubin-compressed images.
- Compression behavior may be absent if disabled macros remain defined, so decompression-only tests are important.
