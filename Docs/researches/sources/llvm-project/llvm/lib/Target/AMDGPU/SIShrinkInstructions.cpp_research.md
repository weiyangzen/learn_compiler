# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/SIShrinkInstructions.cpp

Source group: `group-006463-b486672b0cf2`
Grouped report: `Docs/researches/groups/group-006463-b486672b0cf2_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIShrinkInstructions.cpp`
- Purpose: `SIShrinkInstructions` is a machine pass that reduces AMDGPU instruction size and sometimes improves encodings by converting e64/VOP3 forms to e32 or special compact opcodes when legality permits.
- Important symbols/configuration: Core helpers are `foldImmediates`, `shouldShrinkTrue16`, `shrinkScalarCompare`, `shrinkMIMG`, `shrinkMadFma`, `shrinkScalarLogicOp`, `matchSwap`, and `tryReplaceDeadSDST`. `NumInstructionsShrunk` and `NumLiteralConstantsFolded` track effects. `IsPostRA` gates transforms that require final physical-register knowledge.
- Dependencies: Heavy use of `GCNSubtarget`, `SIInstrInfo`, `SIRegisterInfo`, `MachineRegisterInfo`, AMDGPU opcode/operand helpers, and instruction mutation/build APIs. The pass relies on target queries like `hasVOP3Literal`, `hasSCmpK`, `hasSwap`, `hasTrue16BitInsts`, and `hasFmaakFmamkF64Insts`.
- Integration role: Acts as a late AMDGPU peephole/code-size pass. Pre-RA it often only sets register-allocation hints (notably toward `VCC`), while post-RA it performs concrete opcode rewrites, literal folding, NSA-to-non-NSA MIMG shrinking, `v_swap` formation, and `*_AK`/`*_MK` MAD/FMA conversions.
- Risks: Many transforms are correctness-sensitive around register classes, tied operands, kill/undef flags, and implicit defs/uses. `True16` shrinking is explicitly blocked if registers are outside low-128 VGPR subsets. `matchSwap` does nontrivial local motion reasoning and preserves implicit defs manually. `shrinkMIMG` rewrites operands and reties TFE/LWE cases, so operand layout assumptions matter.
- Study notes: The pass order inside `run` matters. It first handles special move rewrites and swap fusion, then scalar compact forms, then MIMG/MAD/FMA-specific shrinking, and finally generic VOP3-to-e32 shrinking plus a last `foldImmediates` pass on the rebuilt instruction.
