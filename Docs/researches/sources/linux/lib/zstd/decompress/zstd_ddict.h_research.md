# Research: sources/linux/lib/zstd/decompress/zstd_ddict.h

## Purpose

`zstd_ddict.h` declares the decompressor-internal DDict helpers that are not part of the broader public prototypes already published through `<linux/zstd.h>`. It gives decompression implementation files access to dictionary content, dictionary size, and the operation that copies parsed DDict state into a decompression context.

## Important APIs and Data Structures

- `ZSTD_DDict` is an opaque type declared through `<linux/zstd.h>` and implemented in `zstd_ddict.c`.
- `ZSTD_DCtx` is also supplied through the public header and is the target context for copied DDict parameters.
- `ZSTD_DDict_dictContent(const ZSTD_DDict* ddict)` returns the dictionary content pointer held by the DDict.
- `ZSTD_DDict_dictSize(const ZSTD_DDict* ddict)` returns the dictionary size in bytes.
- `ZSTD_copyDDictParameters(ZSTD_DCtx* dctx, const ZSTD_DDict* ddict)` transfers dictionary ID, history window pointers, entropy-table pointers, and repeat offsets from a DDict into a decompression context.

The header comments also document that creation, freeing, size estimation, static initialization, and dictionary-ID extraction prototypes are already provided by `<linux/zstd.h>`.

## Control Flow

There is no executable control flow in this header. Its role is to separate DDict internals from public declarations: files that need only the opaque public DDict API include `<linux/zstd.h>`, while decompression internals include this header to access the content/size helpers and parameter-copy operation.

## Dependencies

The header includes `../common/zstd_deps.h` for `size_t` and `<linux/zstd.h>` for `ZSTD_DDict`, `ZSTD_DCtx`, and public DDict function declarations. It has include guards with `ZSTD_DDICT_H`.

## Integration Points

`zstd_ddict.c` implements all declarations in this header. `zstd_decompress.c` includes it to read DDict content during multi-frame decompression and to initialize a `ZSTD_DCtx` from a pre-digested dictionary in `ZSTD_decompressBegin_usingDDict()`.

Because this header exposes only opaque pointers and helper functions, it preserves ownership of `struct ZSTD_DDict_s` inside `zstd_ddict.c` while still allowing the main decompressor to consume prepared dictionary state.

## Risks

- The accessors assert non-null inputs in the implementation, so callers should not pass `NULL` except to public APIs that explicitly accept a null DDict.
- `ZSTD_copyDDictParameters()` makes the decompression context refer to memory owned or referenced by the DDict. The DDict and underlying dictionary bytes must outlive decompression.
- Any future changes to `ZSTD_DDict` internals require synchronized implementation updates, but this header intentionally hides the struct layout from other files.

## Test and Build Signals

Build coverage should confirm that this header is self-contained for its intended users after including only its declared dependencies. Integration tests come through `zstd_ddict.c` and `zstd_decompress.c`: creating a DDict, starting decompression with it, verifying dictionary ID handling, and freeing the DDict after decompression completes.
