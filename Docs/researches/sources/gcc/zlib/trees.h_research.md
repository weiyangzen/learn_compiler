# Research: sources/gcc/zlib/trees.h

## Purpose
This generated header packages the static Huffman tables and base mapping arrays used by `trees.c` and the deflate implementation. It exists so normal builds can include precomputed constants instead of regenerating them at compile time with `-DGEN_TREES_H`.

## Important APIs/Data Structures
The file defines `static_ltree`, `static_dtree`, `_dist_code`, `_length_code`, `base_length`, and `base_dist`. These constants encode the canonical fixed Huffman literal/distance trees and the translation tables from match length and distance values to deflate code indices.

## Control Flow
There is no runtime control flow in this header; its role is to provide constant data consumed by `trees.c`. The source comment states it is created automatically from the code path in `trees.c` guarded by `GEN_TREES_H`, which makes the header effectively a build artifact committed into the tree.

## Dependencies
The declarations depend on type and macro definitions from the surrounding deflate code, notably `ct_data`, `uch`, `L_CODES`, `D_CODES`, `DIST_CODE_LEN`, `MAX_MATCH`, and `MIN_MATCH`. In practice it is included by `trees.c` when static tables are not being generated inline.

## Integration Points
This header is the precomputed-data companion to `trees.c`. It lets the core compression code start with ready-made fixed trees and mapping tables, avoiding runtime generation on normal ANSI builds. Its symbol names also participate in `zconf.h`’s `Z_PREFIX` remapping.

## Risks
Because the file is generated, manual edits would be brittle and likely overwritten. It must stay synchronized with the code generator logic in `trees.c`; stale generated content would subtly corrupt deflate output. Its dense literal tables are hard to review manually, so regressions can hide unless end-to-end compression tests run.

## Test/Build Signals
The main build signal is that `trees.c` compiles successfully when including this header. Runtime correctness is inferred from successful compression/decompression round trips and from inflate accepting fixed and dynamic blocks generated using these mappings.
