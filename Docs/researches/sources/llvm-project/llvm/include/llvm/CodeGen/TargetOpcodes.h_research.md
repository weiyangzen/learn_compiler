# Research: sources/llvm-project/llvm/include/llvm/CodeGen/TargetOpcodes.h

Source group: `group-006182-8a8b2e69370d`
Grouped report: `Docs/researches/groups/group-006182-8a8b2e69370d_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/TargetOpcodes.h`
Purpose: defines the target-independent opcode namespace used by MIR/codegen before target-specific opcodes begin. Important symbols/configuration: `TargetOpcode` enum is generated from `llvm/Support/TargetOpcodes.def`; helpers `isPreISelGenericOpcode`, `isTargetSpecificOpcode`, and `isPreISelGenericOptimizationHint` classify opcodes by numeric range markers. Dependencies are minimal and generated-data driven. Integration role: this is the canonical boundary for “generic pre-ISel MIR” versus target-selected MIR. Risks/study notes: correctness depends entirely on generated range markers staying consistent; any pass using raw opcode integers should prefer these helpers to avoid misclassifying newly added generic opcodes.
