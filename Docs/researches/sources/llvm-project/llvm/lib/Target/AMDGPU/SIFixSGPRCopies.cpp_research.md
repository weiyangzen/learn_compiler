# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/SIFixSGPRCopies.cpp

Source group: `group-006454-a85864afe46f`
Grouped report: `Docs/researches/groups/group-006454-a85864afe46f_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIFixSGPRCopies.cpp`
Purpose: substantial GCN machine pass that repairs or avoids illegal VGPR↔SGPR copy patterns introduced before/around coalescing, especially across PHIs and SALU/VALU boundaries. Important symbols: `SIFixSGPRCopies`, `V2SCopyInfo`, analyses `analyzeVGPRToSGPRCopy`, lowering in `lowerVGPR2SGPRCopies`, PHI/REG_SEQUENCE helpers, `tryMoveVGPRConstToSGPR`, SCC repair in `fixSCCCopies`, and M0 init merging via `hoistAndMergeSGPRInits`; it depends on dominator info, `SIInstrInfo`, `SIRegisterInfo`, and many AMDGPU-specific register classes/opcodes. Integration/risk: the pass is highly heuristic and mutates regclasses, inserts `V_READFIRSTLANE_B32`, converts work to VALU, legalizes operands, and reasons about control/data dominance; this is a key correctness pass for SI/GCN register-bank legality and merits careful study of the scoring/penalty model.
