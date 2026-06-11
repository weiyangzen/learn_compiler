# Research: sources/llvm-project/clang/test/Sema/usual-float.c

Source group: `group-006057-871369dad0fa`
Grouped report: `Docs/researches/groups/group-006057-871369dad0fa_research.md`

## `sources/llvm-project/clang/test/Sema/usual-float.c`
- Purpose: simple smoke test for usual arithmetic conversions involving typedef’d float types.
- Important symbols/configuration: `typedef float CGFloat;`, expression computing `ang`, and `func((CGFloat)cgf/65535.0f);`.
- Dependencies/integration: plain syntax-only compile with no expected diagnostics.
- Risks/study notes: tiny regression likely guarding type-conversion handling around typedef’d float aliases.
