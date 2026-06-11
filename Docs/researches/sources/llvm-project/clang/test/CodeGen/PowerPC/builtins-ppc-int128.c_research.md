# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-int128.c

Source group: `group-005170-a01089ad98dd`
Grouped report: `Docs/researches/groups/group-005170-a01089ad98dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-int128.c`
Purpose: Verifies packing and unpacking between scalar 64-bit halves and PowerPC vector `__int128` lane representation, with endian-sensitive behavior.

Important symbols/configuration: `__builtin_pack_vector_int128` is expected to build a `<2 x i64>` with different insertion indices on big- vs little-endian, then bitcast to `<1 x i128>`. `__builtin_unpack_vector_int128(..., 0/1)` bitcasts back and extracts the correct lane index depending on endianness. `res_vslll` is declared as `vector signed __int128`.

Dependencies: Requires `+altivec +vsx`, Power8 target, `<altivec.h>`, and uses `-U__XL_COMPAT_ALTIVEC__` to avoid XL compatibility mode differences.

Integration role: This file guards ABI/layout-sensitive lowering for vectorized 128-bit integer support. Endianness is the key integration point because the logical “first half” maps to different i64 lane indices.

Risks: The test is narrowly structural and does not check signed arithmetic or multiple-lane vectors of `__int128`. Because it locks down exact bitcast/insertelement/extractelement form, IR canonicalization changes could require updates.

Study notes: This is a pure layout test. The important idea is that Clang models the value as `<1 x i128>` but constructs/deconstructs it through `<2 x i64>` with endian-specific lane numbering.
