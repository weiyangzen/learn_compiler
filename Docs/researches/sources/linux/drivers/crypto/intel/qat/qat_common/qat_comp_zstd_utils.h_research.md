# Research: sources/linux/drivers/crypto/intel/qat/qat_common/qat_comp_zstd_utils.h

## Purpose
Declares the helper used to decode QAT LZ4S output into Zstd sequence form and exposes the literal-copy granularity constant used by that decoder.

## Important APIs/data structures
Defines `QAT_ZSTD_LIT_COPY_LEN` and declares `qat_alg_dec_lz4s()`.

## Control flow
This header contains no runtime logic. It only publishes the conversion helper contract to compression code.

## Dependencies
Depends on `linux/zstd_lib.h` for the `ZSTD_Sequence` type.

## Integration points
Included by `qat_comp_algs.c` and implemented by `qat_comp_zstd_utils.c`.

## Risks
The header is small, but the declared helper is part of a very format-sensitive path, so any signature drift would break the LZ4S-to-Zstd bridge. The source path in generated documentation must match this file exactly when referenced externally.

## Test/build signals
Build success of the compression code that includes this header is the main signal. Runtime validation comes from successful invocation of the declared helper in the Zstd conversion path.
