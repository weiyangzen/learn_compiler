# Research: sources/gcc/zlib/trees.c

## Purpose
This file implements deflate-side Huffman tree construction, bit emission, block encoding selection, and symbol tallying. It is one of the core compression engines in zlib, responsible for turning literal/match statistics into static or dynamic Huffman-coded deflate blocks or deciding to emit stored blocks instead.

## Important APIs/Data Structures
The key data structures are `ct_data`, `static_tree_desc`, `tree_desc`, and `deflate_state` fields such as `dyn_ltree`, `dyn_dtree`, `bl_tree`, `heap`, `bl_count`, `sym_buf`, `pending_buf`, `bi_buf`, and `bi_valid`. Important internal tables include `extra_lbits`, `extra_dbits`, `extra_blbits`, `bl_order`, `_dist_code`, `_length_code`, `base_length`, and `base_dist`. Exposed internal entry points are `_tr_init`, `_tr_stored_block`, `_tr_flush_bits`, `_tr_align`, `_tr_flush_block`, and `_tr_tally`.

## Control Flow
Initialization starts in `tr_static_init()`, which lazily constructs static literal/distance trees and the distance/length mapping tables. During compression, `_tr_tally()` records each literal or match and updates frequency counts. When a block flush is needed, `_tr_flush_block()` optionally detects text/binary type, builds literal and distance trees with `build_tree()`, derives the bit-length tree with `build_bl_tree()`, computes the estimated cost of dynamic, static, or stored representations, then emits the cheapest block form through `_tr_stored_block()`, `compress_block()` with static trees, or `send_all_trees()` plus `compress_block()` with dynamic trees. Supporting routines handle heap maintenance (`pqdownheap`), bit-length overflow repair (`gen_bitlen`), canonical code generation (`gen_codes`), compressed tree emission (`scan_tree`, `send_tree`), and bit-buffer flushing (`bi_flush`, `bi_windup`).

## Dependencies
`trees.c` depends on `deflate.h`, which pulls in zlib’s compression state definitions and helper macros such as `put_byte`, `Assert`, `Tracev`, `MAX_DIST`, and symbol-buffer layout. When pre-generated tables are used, it also includes `trees.h`. Debug builds additionally depend on `ctype.h` and tracing infrastructure.

## Integration Points
This file is tightly integrated into the deflate pipeline; higher-level deflate logic uses `_tr_tally()` while scanning matches and `_tr_flush_block()` when finishing or flushing blocks. Its exported internal tables are referenced by other compression code via `trees.h` and `zconf.h` prefixing rules, and its decisions directly affect compression ratio, block framing, and wire-format correctness.

## Risks
This is performance- and correctness-critical code with dense bit-level logic, making off-by-one and overflow errors especially dangerous. The manual cost comparison between stored, static, and dynamic encodings depends on many invariants in `deflate_state`. Conditional compilation paths like `GEN_TREES_H`, `NO_INIT_GLOBAL_POINTERS`, `FORCE_STATIC`, `FORCE_STORED`, `LIT_MEM`, and `ZLIB_DEBUG` increase maintenance complexity.

## Test/Build Signals
This file is indirectly validated by `example`, `minigzip`, and especially `infcover.c`, which exercises many inflate-side consequences of emitted trees and even covers `inflate_table()` edge cases built to decode data produced from this logic. Build signals include successful compilation with `deflate.h`/`trees.h` dependencies and correct generation of deflate blocks that downstream inflate code accepts.
