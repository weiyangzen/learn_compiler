# Research: sources/llvm-project/clang/test/Driver/csky-arch.c

Source group: `group-005807-45a488f6b128`
Grouped report: `Docs/researches/groups/group-005807-45a488f6b128_research.md`

## `sources/llvm-project/clang/test/Driver/csky-arch.c`
- Purpose: maps CSKY `-march` names to `-target-cpu` and feature sets.
- Important config: extensive checks for `ck801` through `ck860v`, asserting feature combinations like `+elrw`, `+trust`, `+nvic`, `+vdspv2`, `+7e10`, `+10e60`.
- Integration role: architecture-profile lowering oracle for the CSKY backend.
- Risks/study notes: dense and brittle, but invaluable for visible ISA/feature composition without reading backend tables.
