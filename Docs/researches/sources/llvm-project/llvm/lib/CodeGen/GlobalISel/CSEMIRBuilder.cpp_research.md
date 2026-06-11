# Research: sources/llvm-project/llvm/lib/CodeGen/GlobalISel/CSEMIRBuilder.cpp

Source group: `group-006277-51a990bc2a7b`
Grouped report: `Docs/researches/groups/group-006277-51a990bc2a7b_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/GlobalISel/CSEMIRBuilder.cpp`
- Purpose: extends `MachineIRBuilder` with on-the-fly local CSE and some constant folding when building GlobalISel machine IR.
- Important symbols/config: `getDominatingInstrForID()` reuses or splices dominating equivalent instructions; `buildInstr`, `buildConstant`, and `buildFConstant` do opcode-specific constant folding before CSE lookup; `generateCopiesIfRequired()` handles reuse when destination regs differ.
- Dependencies: requires `GISelCSEInfo`, `GISelInstProfileBuilder`, `GISelChangeObserver`, `Utils.h` constant-folding helpers, and machine IR insertion state from the base builder.
- Integration role: front-end builder layer for GlobalISel legalization/combining/translation, reducing duplicate generic instructions as they are created.
- Risks: CSE is limited to opcodes enabled by `GISelCSEInfo`; reuse across differing destinations may require copies and is disallowed for some multi-def patterns; instruction splicing merges debug locations, which is correct-but-subtle metadata behavior.
- Study notes: the workflow is profile -> query `GISelCSEInfo` -> if hit, reuse/splice/copy; otherwise build normally and memoize. The builder also opportunistically folds many generic arithmetic/compare/cast cases before that lookup.
