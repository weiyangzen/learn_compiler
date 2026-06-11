# Research: sources/llvm-project/clang/test/Driver/hexagon-hvx-qfloat.c

Source group: `group-005810-c31c1f5104f5`
Grouped report: `Docs/researches/groups/group-005810-c31c1f5104f5_research.md`

## `sources/llvm-project/clang/test/Driver/hexagon-hvx-qfloat.c`
Purpose: same structure as the IEEE FP test but for `-mhvx-qfloat`. Important checks require HVX and HVX version `v68+`, with `+hvx-qfloat`/`-hvx-qfloat` feature toggles. Study note: together with the previous file, this isolates per-feature validation from the larger HVX matrix.
