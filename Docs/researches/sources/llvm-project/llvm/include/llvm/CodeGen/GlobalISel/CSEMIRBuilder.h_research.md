# Research: sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/CSEMIRBuilder.h

Source group: `group-006170-a005512941d0`
Grouped report: `Docs/researches/groups/group-006170-a005512941d0_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/CSEMIRBuilder.h`
- Purpose: `MachineIRBuilder` variant that performs per-basic-block CSE and trivial constant folding while building GlobalISel MIR.
- Important symbols: overrides `buildInstr`, `buildConstant`, and `buildFConstant`; internal helpers profile dst/src operands, query dominating equivalent instructions, memoize new MIs, and emit copies when a reused value must materialize into explicit destination regs.
- Dependencies/integration: sits on top of `MachineIRBuilder` and consumes `GISelCSEInfo`/`GISelInstProfileBuilder`.
- Risks/study notes: CSE is dominance-sensitive within a block; copy-materialization rules matter for multi-def and explicit-destination cases; behavior depends on having `GISelCSEInfo` configured.
