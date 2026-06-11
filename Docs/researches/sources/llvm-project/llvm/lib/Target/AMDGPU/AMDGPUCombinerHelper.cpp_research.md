# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUCombinerHelper.cpp

Source group: `group-006431-b65bf9aab370`
Grouped report: `Docs/researches/groups/group-006431-b65bf9aab370_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUCombinerHelper.cpp`
Purpose: Implements AMDGPU-specific GlobalISel combine helpers, mainly around fneg folding, promoted f16 med3 expansion, `fmul+select -> fldexp`, and mask recognition.  
Key symbols/config: utility predicates `fnegFoldsIntoMI`, `opMustUseVOP3Encoding`, `hasSourceMods`, `allUsesHaveSourceMods`, `inverseMinMax`, and helper methods `match/applyFoldableFneg`, `match/applyExpandPromotedF16FMed3`, `matchCombineFmulWithSelectToFldexp`, `matchConstantIs32BitMask`.  
Dependencies/integration: uses `MachineIRBuilder`, `MachineRegisterInfo`, `MIPatternMatch`, `GCNSubtarget`, `SIInstrInfo`, AMDGPU opcodes/intrinsics, and is called from combine rules defined in `AMDGPUCombine.td`.  
Risks/study notes: many profitability checks are code-size/encoding aware, especially source-modifier and VOP3 decisions; multi-use fneg handling rewrites defs and recreates non-negated values, so register replacement order is delicate.
