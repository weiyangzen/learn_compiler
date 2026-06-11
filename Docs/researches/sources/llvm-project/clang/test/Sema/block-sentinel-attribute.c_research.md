# Research: sources/llvm-project/clang/test/Sema/block-sentinel-attribute.c

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/block-sentinel-attribute.c`
Purpose: tests `sentinel` attribute support on variadic block types and calls. Symbols `b`, `z`, `y`, and `bbad` cover invalid non-variadic placement, parameterized sentinel offsets, and call-site missing-sentinel warnings. Integration role: mirrors function sentinel behavior for blocks.
