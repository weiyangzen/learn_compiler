# Research: sources/linux/lib/zlib_deflate/deftree.c

## Purpose
`deftree.c` builds and emits the Huffman-coded DEFLATE blocks used by the kernel zlib compressor. It transforms literal/match tallies from `deflate.c` into stored, static-Huffman, or dynamic-Huffman blocks and writes the bitstream into the deflator pending buffer.

## Important APIs/Data Structures
- Public internal APIs are `zlib_tr_init()`, `zlib_tr_tally()`, `zlib_tr_flush_block()`, `zlib_tr_align()`, `zlib_tr_stored_block()`, and `zlib_tr_stored_type_only()`.
- Static tables include `static_ltree`, `static_dtree`, `dist_code`, `length_code`, `base_length`, and `base_dist`.
- `static_tree_desc`, `tree_desc`, and `ct_data` describe static and dynamic Huffman tree metadata.
- The `deflate_state` fields `dyn_ltree`, `dyn_dtree`, `bl_tree`, heap arrays, bit buffer, literal buffer, distance buffer, and compression length counters are owned here during block construction.

## Control Flow
`zlib_tr_init()` initializes shared static tables once, attaches tree descriptors to the stream state, resets the bit buffer, and starts the first block. During compression, `zlib_tr_tally()` records each literal or match and updates frequency counts. On block flush, `zlib_tr_flush_block()` builds literal/length and distance trees, builds the bit-length tree for dynamic headers, estimates stored/static/dynamic sizes, selects the cheapest legal representation, sends block headers and payload, resets block-local counters, and winds up bits on EOF. Helper routines implement heap construction, bit-length overflow repair, canonical code generation, run-length coding of tree lengths, and stored-block copying.

## Dependencies
The file depends on `<linux/zutil.h>` for zlib constants and memory helpers, `<linux/bitrev.h>` for canonical-code bit reversal, and `defutil.h` for state layout, bit output helpers, and DEFLATE constants.

## Integration Points
`deflate.c` calls the public internal APIs to initialize tree state, tally LZ77 output, and flush blocks. `defutil.h` exposes these declarations and provides `send_bits()`/pending-buffer mechanics. Inflaters depend on the emitted DEFLATE format being valid, especially fixed tables, dynamic tree headers, and flush marker behavior.

## Risks
Canonical Huffman generation is sensitive to code-length overflow, incomplete trees, and bit-reversal rules. The pending buffer overlaps the literal/distance buffers, so `compress_block()` relies on block size limits to avoid overwriting queued output. Stored-block selection requires the original input bytes to still be present in the sliding window; if buffer lifetime assumptions change, fallback-to-stored can become unsafe.

## Test/Build Signals
Round-trip tests should cover highly compressible data, incompressible data, small and large blocks, partial/full/sync/packet flushes, and all compression levels. Build coverage is part of `CONFIG_ZLIB_DEFLATE`; debug builds with zlib assertions or bit-count checking would catch many tree-size and emitted-length mismatches.
