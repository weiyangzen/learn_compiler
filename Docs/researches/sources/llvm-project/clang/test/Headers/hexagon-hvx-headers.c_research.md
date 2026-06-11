# Research: sources/llvm-project/clang/test/Headers/hexagon-hvx-headers.c

Source group: `group-005825-171d2fe05841`
Grouped report: `Docs/researches/groups/group-005825-171d2fe05841_research.md`

## `sources/llvm-project/clang/test/Headers/hexagon-hvx-headers.c`
- Purpose: HVX vector intrinsic lowering test for both direct and umbrella include paths, and for 64B vs 128B HVX lengths.
- Notes: `Q6_Ww_v6mpy_WubWbI_h` on `HVX_VectorPair` must map to different intrinsic variants depending on vector length; this is ABI-relevant because the vector type width changes the IR signature.
