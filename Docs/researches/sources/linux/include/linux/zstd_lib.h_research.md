# Research: sources/linux/include/linux/zstd_lib.h

## Purpose

This header exposes the in-kernel copy of the Zstandard library API. It declares the stable compression/decompression entry points, context objects, streaming interfaces, dictionary interfaces, error helpers, and a large static-linking-only advanced surface. The file is mostly an ABI/API contract: it does not implement compression itself, but it defines the symbols, types, parameter enums, constants, and caller obligations that implementation files must satisfy.

## Important APIs/Data Structures

- Version and constants: `ZSTD_VERSION_MAJOR`, `ZSTD_VERSION_MINOR`, `ZSTD_VERSION_RELEASE`, `ZSTD_VERSION_NUMBER`, `ZSTD_VERSION_STRING`, `ZSTD_MAGICNUMBER`, dictionary/skippable magic constants, `ZSTD_BLOCKSIZE_MAX`, `ZSTD_CONTENTSIZE_UNKNOWN`, and `ZSTD_CONTENTSIZE_ERROR`.
- Simple API: `ZSTD_compress()`, `ZSTD_decompress()`, `ZSTD_getFrameContentSize()`, `ZSTD_findFrameCompressedSize()`, `ZSTD_compressBound()`, `ZSTD_isError()`, `ZSTD_getErrorCode()`, `ZSTD_getErrorName()`, and compression-level query helpers.
- Context API: opaque `ZSTD_CCtx` and `ZSTD_DCtx` with create/free calls, `ZSTD_compressCCtx()`, `ZSTD_decompressDCtx()`, parameter setters, pledged source size, reset directives, and `ZSTD_compress2()`.
- Parameter model: `ZSTD_strategy`, `ZSTD_cParameter`, `ZSTD_dParameter`, `ZSTD_bounds`, and `ZSTD_ResetDirective` define sticky compression/decompression settings and valid bounds.
- Streaming API: `ZSTD_inBuffer`, `ZSTD_outBuffer`, `ZSTD_CStream`, `ZSTD_DStream`, `ZSTD_EndDirective`, `ZSTD_compressStream2()`, legacy stream wrappers, and `ZSTD_decompressStream()`.
- Dictionary API: `ZSTD_CDict`, `ZSTD_DDict`, create/free/use functions, dictionary ID helpers, context dictionary/prefix loading and reference APIs, and memory-size introspection.
- Static-linking-only surface: frame header structs (`ZSTD_FrameHeader`), sequence structs (`ZSTD_Sequence`), compression/frame parameter structs, dictionary load-mode enums, format/checksum/multi-DDict enums, memory-estimation APIs, static workspace initialization, custom allocation hooks, thread-pool hooks, advanced parameter wrappers, block-level sequence producer registration, deprecated buffer-less streaming, and deprecated raw block APIs.

## Control Flow

Single-shot compression follows a direct caller-provided-buffer flow: compute or provide enough destination capacity, call `ZSTD_compress()` or `ZSTD_compress2()`, then test the returned `size_t` with `ZSTD_isError()`. Single-shot decompression similarly requires an upper bound for output capacity and returns bytes regenerated or an encoded error.

Context-based compression creates a `ZSTD_CCtx`, optionally sets sticky parameters and pledged size, optionally loads or references a dictionary/prefix, then compresses a frame. Reset directives separate session reset from parameter reset. Dictionary references and prefixes have different lifetimes: dictionaries can remain sticky, while prefixes are single-use.

Streaming compression uses `ZSTD_inBuffer` and `ZSTD_outBuffer` positions as mutable cursors. `ZSTD_compressStream2()` consumes and produces incrementally under `ZSTD_e_continue`, drains buffers under `ZSTD_e_flush`, and finishes the frame under `ZSTD_e_end`. The caller must repeat calls until the return value indicates the relevant flush/end condition is complete.

Streaming decompression uses `ZSTD_decompressStream()` in a loop. The input and output positions report partial consumption and flushing; a zero return indicates the current frame is fully decoded and flushed, a positive return is a hint for more work/input, and an error code requires context reset before reuse.

The static-only sequence APIs let callers generate, merge, or provide literal/match sequences for compression. The block-level sequence producer API registers a callback on a context or parameter object, after which normal advanced compression calls can delegate block parsing to the producer subject to documented limitations.

## Dependencies

The header includes `linux/types.h` for `size_t` and fixed kernel types, `linux/zstd_errors.h` for `ZSTD_ErrorCode`, and conditionally `linux/limits.h` for `INT_MAX`. It assumes implementation objects exist for every `ZSTDLIB_API` and `ZSTDLIB_STATIC_API` symbol. The static-only section references allocator callbacks, thread-pool opaque types, and sequence producer callback types declared in this file, but implemented elsewhere.

## Integration Points

Consumers include this header to call zstd from kernel code or to compile zstd implementation units against the same declarations. The visible stable section is guarded by `ZSTD_H_235446`; the advanced section is guarded separately by `ZSTD_H_ZSTD_STATIC_LINKING_ONLY`. `ZSTDLIB_API`, `ZSTDLIB_STATIC_API`, `ZSTDLIB_VISIBLE`, and `ZSTDLIB_HIDDEN` control symbol annotation. Dictionary, streaming, and advanced parameter APIs integrate with the same opaque context objects, so misuse in one mode can affect later frames unless reset correctly.

## Risks

- Many APIs return `size_t` where errors are encoded as values; callers must consistently use `ZSTD_isError()`.
- Frame content sizes may be unknown, invalid, or hostile. Callers must not blindly allocate based on untrusted frame headers.
- Sticky parameters, dictionaries, prefixes, sequence producers, and thread pools make context lifetime and reset behavior significant.
- Some referenced dictionary/prefix modes require caller-owned buffers to outlive compression or decompression.
- After streaming errors, the context state is documented as undefined until reset.
- Static-only and experimental enums/functions are explicitly unstable, and several legacy/buffer-less/block APIs are deprecated.
- Multi-threaded compression parameters increase memory use and change blocking behavior.

## Test/Build Signals

Build coverage should verify that stable consumers can include the header without defining static-only feature macros and that advanced users compile with the static-only declarations enabled. Link failures indicate missing zstd implementation symbols rather than header problems. Useful behavioral tests include simple round-trip compression, streaming flush/end loops, dictionary round trips, frame-header parsing for unknown sizes, error-code checks, and compile-time deprecation warnings for legacy APIs.
