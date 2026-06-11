# Research: sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonMCShuffler.h

Source group: `group-006518-b7bbf3b33fd2`
Grouped report: `Docs/researches/groups/group-006518-b7bbf3b33fd2_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonMCShuffler.h`
- Purpose: declares the MC bundle shuffler wrapper and the exported shuffle entry points.
- Important symbols: two constructors for existing-bundle vs bundle-plus-added-instruction use cases; `copyTo`, `reshuffleTo`, and `HexagonMCShuffle` overloads.
- Dependencies/integration: bridges raw `MCInst` bundles to `HexagonShuffler`; used from packet canonicalization and likely assembler emission paths.
- Risks/study notes: API returns `bool` but semantics differ slightly by overload/call site; consumers need to know whether “false” means disabled, invalid, or “no reshuffle needed”.
