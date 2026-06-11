# Research: sources/llvm-project/clang/test/Driver/mips-cpus.c

Source group: `group-005812-93a5a337b132`
Grouped report: `Docs/researches/groups/group-005812-93a5a337b132_research.md`

## `sources/llvm-project/clang/test/Driver/mips-cpus.c`
Purpose: checks that `-mcpu=i6400/i6500` maps to the right `-target-cpu` and also enables related default features like `+msa` and `-noabicalls`. Integration role: validates CPU-name-specific feature bundles. Risk: small but important for vendor CPU presets.
