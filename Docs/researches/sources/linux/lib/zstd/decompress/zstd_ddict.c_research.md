# Research: sources/linux/lib/zstd/decompress/zstd_ddict.c

## Purpose

`zstd_ddict.c` owns the internal representation and lifecycle of `ZSTD_DDict`, the pre-digested dictionary object used to remove dictionary parsing overhead from decompression. It copies or references dictionary bytes, parses Zstd dictionary entropy tables when present, exposes dictionary content metadata, and transfers parsed dictionary state into a `ZSTD_DCtx`.

## Important APIs and Data Structures

- `struct ZSTD_DDict_s` contains the optional owned `dictBuffer`, referenced `dictContent`, `dictSize`, parsed `ZSTD_entropyDTables_t`, `dictID`, `entropyPresent`, and allocator `ZSTD_customMem`.
- `ZSTD_DDict_dictContent()` and `ZSTD_DDict_dictSize()` expose the referenced dictionary payload to decompression code.
- `ZSTD_copyDDictParameters()` copies dictionary identity, history pointers, and entropy-table pointers into a decompression context.
- `ZSTD_createDDict()`, `ZSTD_createDDict_byReference()`, and `ZSTD_createDDict_advanced()` allocate and initialize dynamic DDicts.
- `ZSTD_initStaticDDict()` builds a DDict inside caller-provided aligned storage.
- `ZSTD_freeDDict()`, `ZSTD_estimateDDictSize()`, `ZSTD_sizeof_DDict()`, and `ZSTD_getDictID_fromDDict()` provide lifecycle and introspection helpers.

## Control Flow

DDict creation funnels through `ZSTD_createDDict_advanced()`, which validates that custom allocation and free callbacks are both present or both absent, allocates the DDict object, stores the allocator, and calls `ZSTD_initDDict_internal()`.

`ZSTD_initDDict_internal()` decides whether dictionary bytes are referenced or copied. Reference mode, null dictionaries, and zero-sized dictionaries set `dictBuffer` to `NULL`; copy mode allocates `dictSize` bytes and copies the source into owned memory. It initializes the Huffman table header slot, stores `dictSize`, and calls `ZSTD_loadEntropy_intoDDict()`.

`ZSTD_loadEntropy_intoDDict()` starts with `dictID = 0` and `entropyPresent = 0`. Raw-content dictionaries skip parsing. For auto/full dictionary content, the function requires at least eight bytes and a `ZSTD_MAGIC_DICTIONARY` magic number before reading the dictionary ID and calling `ZSTD_loadDEntropy()` to populate Huffman and FSE decode tables. Full-dictionary mode treats short or non-magic input as `dictionary_corrupted`; auto mode treats it as content-only.

When a DDict is used, `ZSTD_copyDDictParameters()` sets the `ZSTD_DCtx` dictionary history pointers to the dictionary content range and, when `entropyPresent` is set, points the context's LL/ML/OF/HUF table pointers at the DDict's parsed tables and copies repeat offsets.

## Dependencies

The file depends on common Zstd allocation and memory wrappers, CPU feature declarations, FSE/HUF table definitions, `zstd_decompress_internal.h` for `ZSTD_DCtx` and entropy structures, and `zstd_ddict.h` for the local interface. It calls `ZSTD_loadDEntropy()` from `zstd_decompress.c`, so dictionary parsing is split between the DDict owner and the general decompressor.

## Integration Points

`zstd_decompress.c` calls `ZSTD_copyDDictParameters()` from `ZSTD_decompressBegin_usingDDict()` and references `ZSTD_DDict_dictContent()` / `ZSTD_DDict_dictSize()` during multi-frame decompression. Streaming APIs create local DDicts with `ZSTD_DCtx_loadDictionary_advanced()` or attach external ones with `ZSTD_DCtx_refDDict()`.

`ZSTD_getDictID_fromDDict()` feeds the multiple-DDict hash set in `zstd_decompress.c`, allowing a decompression context to choose a referenced dictionary by the frame's requested dict ID.

## Risks

- Reference-mode dictionaries must outlive the DDict and any decompression using it; the object does not own those bytes.
- Static DDict initialization requires 8-byte aligned storage and enough space for the object plus copied dictionary content when copy mode is requested.
- Content-only dictionaries intentionally have no parsed entropy; callers must handle `litEntropy = 0` and `fseEntropy = 0`.
- A parsed DDict stores table pointers into its own entropy member. The DDict must outlive any context using those pointers.
- Full-dictionary mode is stricter than auto mode, so invalid magic or short input changes from content-only behavior to hard failure.

## Test and Build Signals

Useful tests should cover dynamic and static DDict creation, copy and reference load modes, raw content, auto content, full dictionary content, corrupted magic, short dictionaries, custom allocator failure paths, and freeing null or partially initialized DDicts. Integration tests should decompress frames with a matching DDict, a content-only dictionary, no dictionary, and an incorrect dictionary ID to verify the higher-level dictionary checks.
