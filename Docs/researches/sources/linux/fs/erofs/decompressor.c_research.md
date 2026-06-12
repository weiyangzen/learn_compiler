# Research: sources/linux/fs/erofs/decompressor.c

## Purpose
This file implements common EROFS decompression support, including LZ4 decompression, plain data transforms, stream buffer switching for streaming algorithms, compression config parsing, and decompressor subsystem init/exit.

## Important APIs/Data Structures
Important functions are `z_erofs_parse_cfgs`, `z_erofs_fixup_insize`, `z_erofs_stream_switch_bufs`, `z_erofs_init_decompressor`, and `z_erofs_exit_decompressor`. It defines entries in `z_erofs_decomp[]` for shifted, interlaced, LZ4, and conditionally LZMA/DEFLATE/ZSTD. It uses `struct z_erofs_decompress_req` and `struct z_erofs_stream_dctx`.

## Control Flow
LZ4 config loading validates pcluster limits and grows global buffers. LZ4 decompression prepares sparse output pages, detects contiguous lowmem fast paths, handles input/output overlap for inplace IO, optionally copies compressed input into a per-CPU bounce buffer, and invokes safe or partial LZ4 decoding. Plain transforms copy shifted or interlaced bytes without algorithmic decompression. Stream switching advances input and output pages for streaming decompressors, allocating fillgap pages and bouncing overlapping input. Config parsing reads per-algorithm config records from metadata when the on-disk feature is present, otherwise loads legacy LZ4 config.

## Dependencies
The file depends on the kernel LZ4 library, vm_map_ram, EROFS metadata reads, page-pool allocation, on-disk compression config structures, and optional algorithm objects from the other decompressor files.

## Integration Points
Compressed data IO dispatches through `z_erofs_decomp[]`. Superblock setup calls `z_erofs_parse_cfgs`, and module setup/teardown calls decompressor init/exit. Streaming algorithm files reuse `z_erofs_fixup_insize` and `z_erofs_stream_switch_bufs`.

## Risks
Overlap handling and inplace decompression are complex and can corrupt data if page arrays alias unexpectedly. `z_erofs_fixup_insize` assumes zero padding semantics to locate compressed data start. Config parsing must reject algorithms not compiled into the kernel or not supported by the image.

## Test/Build Signals
Tests should cover LZ4 normal, partial, inplace, sparse output, shifted, interlaced, legacy config, per-algorithm config parsing, unsupported algorithm bits, and init failure unwinding.
