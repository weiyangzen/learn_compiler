# Research: sources/linux/lib/zstd/decompress/zstd_decompress_internal.h

## Purpose

`zstd_decompress_internal.h` defines decompressor-private tables, state types, constants, and shared helper prototypes used across Zstd decompression modules. It is the central internal contract for `ZSTD_DCtx` layout and entropy table storage.

## Important APIs and Data Structures

- Base/additional-bit tables include `LL_base`, `OF_base`, `OF_bits`, and `ML_base`, used when rebuilding sequence symbols.
- `ZSTD_seqSymbol_header` and `ZSTD_seqSymbol` describe FSE decoding table entries.
- `ZSTD_entropyDTables_t` stores literal-length, offset, match-length, Huffman, repeat-offset, and temporary workspace tables.
- `ZSTD_dStage`, `ZSTD_dStreamStage`, and `ZSTD_dictUses_e` encode frame, streaming, and dictionary-use state machines.
- `ZSTD_DDictHashSet` stores multiple referenced decompression dictionaries.
- `ZSTD_litLocation_e` records whether literals are outside destination, in destination, or split.
- `struct ZSTD_DCtx_s` contains entropy state, frame parameters, checksum state, dictionary references, streaming buffers, literal buffers, output history pointers, and optional BMI2/fuzzing state.
- Shared declarations include `ZSTD_loadDEntropy()` and `ZSTD_checkContinuity()`.

## Control Flow

The header itself has no runtime flow, but its enums define the legal phases used by frame and stream decompression. A decompression context progresses through frame-header parsing, block-header parsing, block decompression, checksum verification, skippable-frame handling, and streaming read/load/flush phases. Block decompression mutates the context's literal, entropy, dictionary, and history fields.

## Dependencies

It depends on `common/mem.h` for byte-sized integer aliases and `common/zstd_internal.h` for Zstd limits such as `MaxLL`, `MaxML`, `MaxOff`, FSE logs, and repeat-offset count. It also references Huffman table sizing and public Zstd frame/custom-memory types available through the shared internal headers.

## Integration Points

Every decompression source that needs `ZSTD_DCtx` internals includes this header. Dictionary loading fills `ZSTD_entropyDTables_t`; block decompression consumes and updates it; streaming decompression uses the stage and buffer fields; public wrapper modules treat the struct opaquely through `<linux/zstd.h>`.

## Risks

`ZSTD_DCtx_s` layout is tightly coupled to static context sizing, workspace sizing, and dictionary reuse. Changing literal buffer sizes can alter overwrite safety in the block decoder. Entropy table capacities must remain large enough for both normal decoding and temporary dictionary-building workspace. State fields such as `previousDstEnd`, `prefixStart`, `virtualStart`, and `dictEnd` are pointer-arithmetic sensitive and must maintain continuity invariants.

## Test and Build Signals

Build signals include successful static-context size estimation and compilation of all decompression modules. Runtime signals include correct frame-stage transitions, dictionary reuse behavior, streaming output continuity, checksum validation, and block decoding using default, repeated, and dictionary-provided entropy tables.
