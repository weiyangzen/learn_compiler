# Research: sources/linux/drivers/crypto/intel/qat/qat_common/qat_comp_algs.c

## Purpose
Implements QAT asynchronous compression algorithms for deflate and Zstd-related variants, including native hardware compression/decompression, LZ4S-to-Zstd translation, software fallback selection, request marshalling, and algorithm registration gated by device capabilities.

## Important APIs/data structures
Key structures are `struct qat_zstd_scratch`, `struct qat_compression_ctx`, `struct qat_compression_req`, and `struct qat_callback_params`. Important routines include `qat_comp_alg_init_tfm()`, `qat_comp_alg_compress_decompress()`, `qat_comp_alg_callback()`, `qat_comp_generic_callback()`, `qat_comp_alg_zstd_decompress()`, `qat_comp_lz4s_zstd_callback()`, and registration helpers for deflate, LZ4S, and native Zstd. It uses `qat_comp_req.h`, `qat_bl.h`, `qat_algs_send.h`, and `qat_comp_zstd_utils.h`.

## Control flow
Transform init selects a QAT compression instance and builds a firmware context template. Each request maps source and destination SG lists, optionally appends an overflow buffer for compression, fills a firmware request using the template, and submits it on the compression TX ring. On completion, `qat_comp_generic_callback()` decodes produced/consumed counters and status, handles overflow or CNV failures, optionally invokes an algorithm-specific callback, frees DMA mappings, completes the acomp request, and drains backlog. Native Zstd decompression may fall back to software after inspecting the frame header, while the LZ4S-backed Zstd path either uses hardware for large eligible compressions or a software fallback transform for smaller or unsupported shapes.

## Dependencies
Depends on Linux acomp APIs, DMA mapping, workqueue-compatible stream locking, kernel Zstd helpers, QAT compression instance management, and the shared backlog sender.

## Integration points
This file bridges Linux acomp requests to the QAT compression service and also to software fallback `zstd` implementations when hardware limits are exceeded. It uses the helper in `qat_comp_zstd_utils.c` to reinterpret LZ4S output as Zstd sequences.

## Risks
The code mixes hardware and software compression pipelines, so buffer ownership and output-length semantics must stay aligned across both. The LZ4S-to-Zstd callback is especially subtle because it may reuse the destination SG buffer as both intermediate LZ4S storage and final Zstd output. Overflow handling depends on a device-managed extra buffer and on accurate produced-byte counters from firmware.

## Test/build signals
Build signals include successful registration of `deflate` and conditional `zstd` acomp algorithms. Runtime signals are correct fallback selection, valid produced sizes, absence of `-E2BIG` under properly sized buffers, and stable compress/decompress round trips for deflate, native Zstd, and LZ4S-backed Zstd paths.
