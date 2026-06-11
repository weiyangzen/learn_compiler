# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/ppc-tmmintrin.c

Source group: `group-005174-7b5d3f01ecf3`
Grouped report: `Docs/researches/groups/group-005174-7b5d3f01ecf3_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc-tmmintrin.c`
This file covers SSSE3 compatibility lowering from `<tmmintrin.h>`. The important operations are abs, alignr, horizontal add/sub with and without saturation, byte shuffle, sign, `maddubs`, and `mulhrs`, implemented through `vec_perm`, `vec_sld`, `vec_slo/sro`, `vec_add/sub/subs`, unpacks, and pack operations; MMX forms extract the low 64 bits. The main study note is that many operations are emulated compositions rather than single instructions, making endian-sensitive permute masks the key risk.
