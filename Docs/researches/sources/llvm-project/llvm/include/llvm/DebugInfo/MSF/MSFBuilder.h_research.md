# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/MSF/MSFBuilder.h

Source group: `group-006187-d99184cdcf84`
Grouped report: `Docs/researches/groups/group-006187-d99184cdcf84_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/MSF/MSFBuilder.h`
Purpose: declares the builder used to construct or rewrite MSF layouts and streams. Important symbols: `MSFBuilder::create`, stream-add/update APIs, block-map / directory-block hint setters, block allocation accounting, `generateLayout()`, and `commit()`. Dependencies/integration: uses `MSFLayout`, `BumpPtrAllocator`, `BitVector`, and feeds the PDB native builders that need concrete stream numbers and block assignments. Risks/study notes: stability of existing layouts is a design goal (`MinBlockCount`, explicit block hints); failure modes include invalid block sizes, reserved-block exhaustion, and growth denial when `CanGrow` is false.
