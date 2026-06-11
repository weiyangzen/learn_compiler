# Research: sources/llvm-project/llvm/lib/Target/Lanai/Lanai.td

Source group: `group-006518-b7bbf3b33fd2`
Grouped report: `Docs/researches/groups/group-006518-b7bbf3b33fd2_research.md`

## `sources/llvm-project/llvm/lib/Target/Lanai/Lanai.td`
- Purpose: top-level TableGen description of the Lanai target.
- Important config: includes schedule/register/calling-conv/instr descriptions, defines `LanaiInstrInfo`, processor models `generic` and `v11`, `LanaiInstPrinter`, and `Target` record `Lanai`.
- Dependencies/integration: source for all generated `LanaiGen*` artifacts named in CMake and included across the backend.
- Risks/study notes: most backend structure is table-driven from included `.td` files; this file is the root to follow when generated enums/matchers matter.
