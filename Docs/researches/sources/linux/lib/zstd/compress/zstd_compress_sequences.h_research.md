# Research: sources/linux/lib/zstd/compress/zstd_compress_sequences.h

## Purpose
`zstd_compress_sequences.h` declares the internal API for choosing sequence symbol encodings, building FSE compression tables, and encoding the sequence bitstream.

## Important APIs/data structures
The header defines `ZSTD_DefaultPolicy_e`, with `ZSTD_defaultDisallowed` and `ZSTD_defaultAllowed`, to control whether default FSE tables are valid for a symbol stream. It declares `ZSTD_selectEncodingType()`, `ZSTD_buildCTable()`, `ZSTD_encodeSequences()`, `ZSTD_fseBitCost()`, and `ZSTD_crossEntropyCost()`. The signatures expose the core sequence data model: `SeqDef` arrays, LL/ML/OF code tables, `FSE_CTable`, normalized default distributions, repeat modes, strategy, and long-offset/BMI2 flags.

## Control flow
The header itself contains no executable flow. It describes a pipeline: analyze counts and choose a symbol encoding type, build or reuse the matching FSE table and optional table header, then encode the sequence stream with the prepared tables.

## Dependencies
It includes `zstd_compress_internal.h` for `SeqDef`, common `fse.h` for FSE table and repeat types, and `zstd_internal.h` for `SymbolEncodingType_e` and `ZSTD_strategy`. This is a compression-private interface whose declarations are meaningful only with Zstd's internal sequence code tables and entropy state.

## Integration points
The header is used by block entropy-stat construction and by superblock sub-block compression. Its cost helper declarations are also integration points for size-estimation code that needs to choose sub-block boundaries before final encoding.

## Risks
Callers must keep `count`, `max`, `codeTable`, and `nbSeq` coherent; the implementation assumes counts describe the same code table that will be encoded. `ZSTD_buildCTable()` can mutate `count`, so passing shared count buffers without understanding that behavior can cause subtle bugs. `ZSTD_encodeSequences()` requires valid FSE tables for all code values present in the sequence arrays.

## Test/build signals
Build coverage checks that all internal users agree on the ABI. Runtime tests should validate each encoding type, default-table allowed/disallowed policy, table-repeat state transitions, and long-offset sequence emission.
