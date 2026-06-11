# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/SILoadStoreOptimizer.cpp

Source group: `group-006459-46db136ffbbd`
Grouped report: `Docs/researches/groups/group-006459-46db136ffbbd_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SILoadStoreOptimizer.cpp`
Purpose: AMDGPU machine pass that merges adjacent/compatible memory ops and rewrites some FLAT/GLOBAL addressing to materialize larger immediate offsets. It targets DS, scalar memory, buffer/tbuffer, image, flat/global loads/stores.

Important symbols/configuration:
- `InstClassEnum` groups mergeable instruction families; `GLOBAL_LOAD/GLOBAL_STORE` are synthetic common classes, not direct `CombineInfo` classes.
- `CombineInfo` captures one candidate instruction: opcode-derived class, width, element size, offsets/dmask, addressing operands, cache policy (`CPol`), and order. `setMI` is the central decoder from `MachineInstr`.
- `AddressRegs`, `getRegs`, `getInstClass`, `getInstSubclass`, `getOpcodeWidth` encode opcode-family metadata.
- `offsetsCanBeCombined`, `dmasksCanBeCombined`, `widthsFit`, `getNewOpcode`, `getSubRegIdxs`, `getTargetRegisterClass` implement legality and merged-op selection.
- Merge emitters are split by family: `mergeRead2Pair`, `mergeWrite2Pair`, `mergeSMemLoadImmPair`, `mergeBuffer*`, `mergeTBuffer*`, `mergeFlat*`, `mergeImagePair`.
- `promoteConstantOffsetToImm` and helpers (`processBaseWithConstOffset*`, `computeBase`, `updateBaseAndOffset`, `updateAsyncLDSAddress`) try to reuse nearby base computations so FLAT/GLOBAL instructions can use legal immediate offsets.
- Legacy and new-PM entrypoints: `SILoadStoreOptimizerLegacy`, `SILoadStoreOptimizerPass::run`.

Dependencies:
- Core LLVM codegen APIs: `MachineFunction`, `MachineInstr`, `MachineMemOperand`, `MachineRegisterInfo`, `AliasAnalysis`.
- AMDGPU target interfaces: `GCNSubtarget`, `SIInstrInfo`, `SIRegisterInfo`, opcode/operand metadata from `AMDGPU` helpers.

Integration role:
- Runs on machine SSA (`getRequiredProperties().setIsSSA()`).
- Uses alias analysis and register-dependence checks to determine whether candidate instructions can be hoisted/sunk across intervening instructions.
- Preserves CFG only; mutates memory ops, register copies, and live virtual registers.

Risks:
- Merge legality is heavily opcode-specific; adding new opcodes or operand layouts requires updating multiple dispatch tables (`getInstClass`, `getRegs`, `getNewOpcode`, width logic).
- `promoteConstantOffsetToImm` depends on recognizing specific address-construction patterns (`REG_SEQUENCE` + `V_ADD_CO/V_ADDC`, or `V_ADD_U64_e64`); alternative patterns are silently ignored.
- DS/ST64 rebasing and async LDS-address correction are subtle; regressions would likely appear as wrong addressing rather than verifier failures.
- The pass mutates register classes and inserts copies/`REG_SEQUENCE`; wrong subreg handling would break wide-load/store decomposition.

Study notes:
- The file’s structure is: classify/decode instruction, test merge legality, emit merged instruction, then block-level collection/optimization loop.
- `collectMergeableInsts` first tries address-immediate promotion, then groups instructions by same-base-address before offset sorting.
- `checkAndPrepareMerge` is the key pre-merge gate: same subclass, widths/offsets/dmasks legal, and motion across intervening instructions safe.
