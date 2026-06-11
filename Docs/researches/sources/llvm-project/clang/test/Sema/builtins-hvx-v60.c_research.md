# Research: sources/llvm-project/clang/test/Sema/builtins-hvx-v60.c

Source group: `group-006051-906907c1e9a5`
Grouped report: `Docs/researches/groups/group-006051-906907c1e9a5_research.md`

## `sources/llvm-project/clang/test/Sema/builtins-hvx-v60.c`
Purpose: HVX availability matrix at `hvxv60`: v60 builtin accepted, v62/v65 rejected. Configuration adds `+hvx-length128b` and `+hvxv60` on `hexagonv60`. Integration role: target-feature gating for vector builtins, parallel to the scalar Hexagon series.
