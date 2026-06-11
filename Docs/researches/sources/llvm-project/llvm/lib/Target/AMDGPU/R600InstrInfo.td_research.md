# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/R600InstrInfo.td

Source group: `group-006453-2bc8ebd31b92`
Grouped report: `Docs/researches/groups/group-006453-2bc8ebd31b92_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/R600InstrInfo.td`
- Purpose: defines R600-specific DAG nodes used by lowering/selection.
- Key symbols:
  - `R600dummy_chain` for ordering vector trunc-store expansions.
  - `R600_EXPORT` SDNode type/profile for export side effects.
- Integration role: minimal but important bridge between `R600ISelLowering.cpp` DAG construction and the larger instruction-pattern file.
- Risks: `DUMMY_CHAIN` is a deliberate legalization hack; if combine/legalize phases change, its assumptions may age poorly.
- Study notes: this file is intentionally tiny; the actual instruction patterns consuming these SDNodes live in `R600Instructions.td`.
