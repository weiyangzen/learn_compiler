# Research: sources/llvm-project/llvm/lib/CodeGen/GlobalISel/LegalizerInfo.cpp

Source group: `group-006281-4d1f3749a75b`
Grouped report: `Docs/researches/groups/group-006281-4d1f3749a75b_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/GlobalISel/LegalizerInfo.cpp`
- Purpose: implements the core GlobalISel legality query path, turning opcode/type/MMO queries into `LegalizeActionStep`s and validating that target rule tables are coherent.
- Important symbols: `DisableGISelLegalityCheck`, `VerboseVerifyLegalizerInfo`, `operator<<(LegalizeAction)`, `LegalityQuery::print`, `LegalizeRuleSet::apply`, `verifyTypeIdxsCoverage`, `verifyImmIdxsCoverage`, `LegalizerInfo::getAction`, `verify`, and `machineFunctionIsIllegal`.
- Dependencies: `MachineInstr`, `MachineRegisterInfo`, `MCInstrInfo`, `LLT`, `LegalizeRuleSet`, `TargetOpcode`; falls back to `getLegacyLegalizerInfo()` when no GlobalISel rule exists.
- Integration role: this is the legality oracle used by later GlobalISel passes, including pre/post-legalizer transforms and debug verification; `machineFunctionIsIllegal` is the cross-pass “is this MIR still legal?” helper.
- Risks: many checks are `#ifndef NDEBUG` only; rule aliasing forbids alias chains; rule verification assumes dense type/imm indices starting at 0; `G_UNMERGE_VALUES` needs bespoke type extraction, so odd operand layouts are easy to mishandle.
- Study notes: follow the path `MachineInstr -> collected LLTs/MMOs -> LegalityQuery -> RuleSet::apply`; the sanity helpers show what a target rule is allowed to mutate without creating trivial legalization loops.
