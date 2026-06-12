# Research: sources/linux/include/linux/xz.h

## Purpose
This header declares the XZ and MicroLZMA decompressor interfaces used by kernel and standalone/preboot code. It defines operation modes, decoder return codes, buffer passing structures, opaque decoder state types, lifecycle APIs, and optional internal CRC32 support for environments without the kernel CRC32 module.

## Important APIs/Data Structures
`enum xz_mode` selects `XZ_SINGLE`, `XZ_PREALLOC`, or `XZ_DYNALLOC`. `enum xz_ret` reports progress, stream completion, unsupported checks, memory failures, memory-limit failures, format/options/data errors, and buffer-progress errors. `struct xz_buf` holds input and output buffer pointers plus current positions and sizes. XZ APIs are `xz_dec_init()`, `xz_dec_run()`, `xz_dec_reset()`, and `xz_dec_end()` operating on opaque `struct xz_dec`.

MicroLZMA support uses opaque `struct xz_dec_microlzma` with `xz_dec_microlzma_alloc()`, `xz_dec_microlzma_reset()`, `xz_dec_microlzma_run()`, and `xz_dec_microlzma_end()`. Optional standalone CRC helpers are `xz_crc32_init()` and `xz_crc32()` when `XZ_INTERNAL_CRC32` is true.

## Control Flow
For XZ streams, callers allocate a decoder with a mode and dictionary maximum, repeatedly populate `struct xz_buf`, and call `xz_dec_run()` until it returns `XZ_STREAM_END` or an error. Single-call mode expects enough output for the complete result and uses the output buffer as dictionary workspace; multi-call modes preserve decoder state across calls and return `XZ_OK` when more input or output space is needed. `xz_dec_reset()` reuses a multi-call decoder for another stream, and `xz_dec_end()` releases resources.

For MicroLZMA, callers allocate a decoder with mode and fixed dictionary size, reset it with exact compressed and uncompressed size information, then call `xz_dec_microlzma_run()` until `XZ_STREAM_END` or `XZ_DATA_ERROR`. Unlike the main XZ API, MicroLZMA can keep returning `XZ_OK` when the caller has not provided enough input or output, so the caller must enforce forward progress externally.

## Dependencies
The header includes kernel `stddef` and type headers under `__KERNEL__`, otherwise userspace `stddef.h` and `stdint.h`. Compile-time feature flags such as `XZ_DEC_SINGLE`, `XZ_DEC_PREALLOC`, `XZ_DEC_DYNALLOC`, `XZ_DEC_ANY_CHECK`, and `XZ_INTERNAL_CRC32` affect available modes and return-code behavior. Normal in-kernel builds use the kernel CRC32 module, while standalone or boot-time builds may use the internal CRC32 declarations.

## Integration Points
The main XZ decoder is used by compressed kernel, module, filesystem, and initramfs paths that need bounded decompression. MicroLZMA is documented for EROFS-style raw LZMA streams with a compact custom header. Preboot and standalone code can use the same header with reduced feature sets and internal CRC support to minimize dependencies.

## Risks
Dictionary sizing is security-sensitive for untrusted input: `XZ_DYNALLOC` can return memory errors and must be bounded by `dict_max`, while `XZ_PREALLOC` can reject streams with `XZ_MEMLIMIT_ERROR`. In single-call mode, failed decodes leave output beyond the original `out_pos` undefined and do not update positions. Unsupported integrity checks may be recoverable only in builds that support `XZ_DEC_ANY_CHECK`. MicroLZMA can loop indefinitely if the caller cannot eventually provide the promised compressed and uncompressed sizes. Passing inconsistent buffer positions or NULL pointers except in the documented empty-buffer cases violates the contract.

## Test/Build Signals
Build signals include kernel and standalone compilation, all three XZ modes, reduced preboot feature sets, and `XZ_INTERNAL_CRC32` on and off. Runtime signals include valid XZ stream completion, truncated/corrupt stream errors, unsupported check behavior, dictionary limit failures, output-buffer exhaustion in single-call mode, decoder reset reuse, MicroLZMA exact and inexact size handling, and CRC32 known-answer checks when the internal CRC path is enabled.
