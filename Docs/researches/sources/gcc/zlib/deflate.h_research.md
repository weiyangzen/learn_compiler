# Research: sources/gcc/zlib/deflate.h

## Purpose
`deflate.h` is the internal contract for zlib compression state. It is not an application-facing header; it defines the constants, data structures, macros, and tree interfaces that `deflate.c` and related implementation files use to coordinate LZ77 matching and Huffman block construction.

## Important APIs/Data Structures
- Compression-format constants: `LENGTH_CODES`, `LITERALS`, `L_CODES`, `D_CODES`, `BL_CODES`, `HEAP_SIZE`, `MAX_BITS`, `Buf_size`.
- Stream-status constants: `INIT_STATE`, optional `GZIP_STATE`, `EXTRA_STATE`, `NAME_STATE`, `COMMENT_STATE`, `HCRC_STATE`, `BUSY_STATE`, `FINISH_STATE`.
- `ct_data`: Huffman tree node representation with overlapping frequency/code and parent/bit-length fields.
- `tree_desc` and forward-declared `static_tree_desc`: tree metadata used by tree-building code.
- `deflate_state` / `internal_state`: full compressor state, including:
  - stream linkage and wrapper/header fields;
  - sliding-window and hash-chain tables;
  - match-finding configuration and current match state;
  - dynamic/static Huffman trees and heaps;
  - symbol/pending buffers, bit accumulator, and high-water guard tracking.
- Macros: `put_byte`, `MIN_LOOKAHEAD`, `MAX_DIST`, `WIN_INIT`, `d_code`.
- Inline tally macros `_tr_tally_lit` and `_tr_tally_dist` when `ZLIB_DEBUG` is off, with separate layouts for `LIT_MEM` and non-`LIT_MEM` builds.

## Control Flow
- The header itself does not execute logic, but it shapes compressor control flow by defining:
  - the wrapper-state machine constants consumed by `deflate()`;
  - the memory layout for pending output and match-symbol accumulation;
  - the invariants that govern longest-match scanning and block flushing.
- The tree helper declarations are the call boundary from compression logic into Huffman tree construction and block writing.

## Dependencies
- Includes `zutil.h`, which supplies basic zlib types, memory helpers, and platform/compiler configuration macros.
- Declares references to `_length_code[]` and `_dist_code[]`, which are provided elsewhere in zlib.

## Integration Points
- Included directly by [sources/gcc/zlib/deflate.c](/home/sansha-2/Github/learn_compiler/sources/gcc/zlib/deflate.c:1).
- Supplies the type and macro contract that `trees.c`-side functions consume and mutate.
- Its `deflate_state` layout is indirectly relied on by consumers of advanced compressor APIs such as `deflateCopy()`, `deflatePrime()`, and dictionary operations.

## Risks
- Because this is an internal header, any structural change has broad ABI-like impact inside the zlib implementation even if the public `zlib.h` API remains unchanged.
- The symbol-buffer overlay and macro-heavy tally paths depend on exact size relationships; careless edits can create silent memory overlap bugs.
- Wrapper-state constants are serialized into control flow in `deflate.c`; changing them without matching logic updates would break state validation.

## Test/Build Signals
- This header is required for successful compilation of `deflate.c`; structural or declaration mismatches will fail the compressor build quickly.
- Runtime coverage comes indirectly from all tests/examples that invoke compression paths, especially [sources/gcc/zlib/example.c](/home/sansha-2/Github/learn_compiler/sources/gcc/zlib/example.c:1), which exercises dictionary, flush, and parameter-switch features backed by this state definition.
