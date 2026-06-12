# Research: sources/linux/lib/zstd/compress/zstd_compress_sequences.c

## Purpose
`zstd_compress_sequences.c` implements sequence-section entropy selection, FSE table construction, and bitstream emission for Zstd sequences. It turns per-sequence literal-length, match-length, and offset-code streams into the compressed sequence payload.

## Important APIs/data structures
Exported functions include `ZSTD_selectEncodingType()`, `ZSTD_buildCTable()`, `ZSTD_encodeSequences()`, `ZSTD_fseBitCost()`, and `ZSTD_crossEntropyCost()`. Key data structures are `FSE_CTable`, `FSE_repeat`, `SeqDef`, per-symbol count arrays, default normalized distributions, and code tables for LL/ML/OF symbols. The internal `ZSTD_BuildCTableWksp` combines normalization storage and FSE build workspace for compressed table creation.

## Control flow
Encoding-type selection first handles the single-symbol case, choosing RLE or basic tables depending on default-table eligibility and sequence count. For faster strategies below `ZSTD_lazy`, it uses simple heuristics: repeat previous tables for small blocks when valid, default tables for low sequence counts or weak concentration, otherwise compressed tables. For lazy and stronger strategies, it estimates bit costs for default, repeat, and freshly compressed FSE tables, then picks the cheapest.

`ZSTD_buildCTable()` writes the table representation matching the selected mode. RLE builds an RLE CTable and emits the repeated code byte. Repeat copies the previous CTable without emitting a table. Basic builds from the default normalized table. Compressed mode normalizes counts, writes the normalized-count header, and builds a new CTable.

`ZSTD_encodeSequences()` dispatches to a BMI2-specialized body when available, then encodes sequences in reverse order. It initializes FSE states from the final sequence, writes extra bits for literal length, match length, and offset, loops backward through earlier sequences, flushes FSE states, and closes the bitstream. Long offsets split offset bits to avoid overflowing the bit accumulator.

## Dependencies
The file depends on `zstd_compress_sequences.h`, which imports internal compression definitions, common FSE APIs, bitstream APIs, entropy default tables, and Zstd error/debug macros. It relies on `LL_bits`, `ML_bits`, `OffFSELog`, `MLFSELog`, `LLFSELog`, `MaxSeq`, `MaxLL`, `MaxML`, and `MaxOff` from common internal headers.

## Integration points
Block entropy-building code uses `ZSTD_selectEncodingType()` and `ZSTD_buildCTable()` to prepare sequence entropy metadata. `zstd_compress_superblock.c` uses `ZSTD_encodeSequences()` indirectly when writing sub-block sequence sections and uses `ZSTD_fseBitCost()`/`ZSTD_crossEntropyCost()` for sub-block size estimates. Match finders populate `SeqStore_t`; this file consumes the resulting code tables and `SeqDef` entries after `ZSTD_seqToCodes()`.

## Risks
The cost model influences compression ratio and compatibility with repeat/default table choices; incorrect estimates can regress size or speed. Reverse-order bitstream encoding has accumulator-size sensitivities, especially on 32-bit builds and with long offsets. The compressed-table path temporarily decrements the last symbol count to match FSE encoding constraints, so count ownership and reuse must be handled carefully by callers. Compatibility guards in superblock code rely on accurate `lastCountSize` metadata from table construction.

## Test/build signals
Strong signals include round-trip tests with zero, one, and many sequences; distributions that select each symbol encoding type; lazy versus fast strategies; long-window offsets; 32-bit and 64-bit builds; BMI2 and non-BMI2 paths; and decoder compatibility tests for small FSE table headers and tiny sequence bitstreams.
