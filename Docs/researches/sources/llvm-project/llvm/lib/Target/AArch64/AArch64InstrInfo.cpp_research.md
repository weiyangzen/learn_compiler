# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64InstrInfo.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/lib/Target/AArch64/AArch64InstrInfo.cpp`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/AArch64/AArch64InstrInfo.cpp/chunk-a91d819b0c74-00001-of-00002_research.md` |
| 2 | 262144-427216 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/AArch64/AArch64InstrInfo.cpp/chunk-a91d819b0c74-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-a91d819b0c74-00001-of-00002`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64InstrInfo.cpp`

**Purpose:** Implements much of LLVM’s AArch64 `TargetInstrInfo` behavior: instruction sizing, branch analysis and insertion, select lowering, compare optimization, load/store addressing analysis, stack slot spill/fill emission, physical register copies, frame-offset rewriting, CFI generation, and machine-combiner hooks.

**Important symbols and configuration:**
- `AArch64InstrInfo::AArch64InstrInfo` wires generated instruction info with `AArch64RegisterInfo` and subtarget state.
- Hidden debug options restrict branch displacement/search behavior: `aarch64-cb-offset-bits`, `aarch64-tbz-offset-bits`, `aarch64-cbz-offset-bits`, `aarch64-bcc-offset-bits`, `aarch64-b-offset-bits`, `aarch64-search-limit`.
- `getInstSizeInBytes` handles inline asm, meta instructions, stackmap/patchpoint/statepoint, XRay patchable sleds, `MOVaddr`, `MOVi*imm`, bundles, tail-call return signing, and LFI rewrite size overrides.
- Branch helpers include `parseCondBranch`, `getBranchDisplacementBits`, `analyzeBranch`, `analyzeBranchPredicate`, `reverseBranchCondition`, `insertBranch`, `removeBranch`, `insertIndirectBranch`, and `optimizeTerminators`.
- Compare/flags logic centers on `analyzeCompare`, `optimizeCompareInstr`, `substituteCmpToZero`, `removeCmpToZeroOrOne`, `optimizePTestInstr`, `examineCFlagsUse`, `sForm`, `convertToNonFlagSettingOpc`, and `convertToFlagSettingOpc`.
- Memory/addressing utilities include `getMemOpInfo`, `getMemOperandWithOffsetWidth`, `getLoadStoreImmIdx`, `getUnscaledLdSt`, `canFoldIntoAddrMode`, `emitLdStWithAddr`, `shouldClusterMemOps`, and frame-index helpers `isAArch64FrameOffsetLegal` / `rewriteAArch64FrameIndex`.
- Register movement/spill code is implemented through `copyPhysReg`, tuple copy helpers, `storeRegToStackSlot`, and `loadRegFromStackSlot`.
- Frame and unwind support includes `emitFrameOffset`, `createDefCFA`, `createCFAOffset`, scalable-stack decomposition helpers, and Windows SEH pseudo recognition.

**Dependencies and local integration:**
- Depends heavily on LLVM CodeGen types: `MachineInstr`, `MachineBasicBlock`, `MachineFunction`, `MachineRegisterInfo`, `MachineFrameInfo`, `MachineMemOperand`, `TargetRegisterInfo`, `TargetInstrInfo`, `RegScavenger`, and stackmap/patchpoint operand helpers.
- Uses AArch64-specific generated and target headers: `AArch64GenInstrInfo.inc`, `AArch64InstrInfo.h`, `AArch64Subtarget`, `AArch64MachineFunctionInfo`, `AArch64ExpandImm`, `AArch64PointerAuth`, `AArch64AddressingModes`, and register/opcode namespaces.
- Integrates with LLVM passes that need target hooks: branch folding, if-conversion/select insertion, register allocation spill/fill, post-RA pseudo expansion, prologue/epilogue insertion, machine combiner, load/store pairing, CFI/SEH emission, and frame-index elimination.

**Behavioral notes:**
- Branch condition encoding uses `Cond[0] == -1` to distinguish folded compare-and-branch forms from normal `Bcc`; later functions depend on that exact operand layout.
- Long branch insertion prefers plain `B` with linker thunking when `X16` is free, may use a scavenged GPR in cold non-BTI blocks, and otherwise spills `X16`; it rejects red-zone cases.
- Select insertion can expand `cbz/tbz/cb` conditions into explicit compares/tests, then emit `csel/fcsel`; simple `+1`, `~x`, and `-x` producers can fold into `csinc/csinv/csneg`.
- PTEST optimization is conservative around NZCV liveness and element-size semantics, especially for SVE predicate-producing instructions.
- Load/store pairing is guarded by volatility, memory operand flags (`MOSuppressPair`, `MOStridedAccess`), Windows CFI frame setup/destroy constraints, subtarget performance flags, endian/SVE vector-size constraints, opcode compatibility, and offset legality.
- Stack/frame offset logic supports fixed and scalable offsets, including SVE predicate/data vector decomposition and DWARF expressions involving `VG`.

**Risks and sharp edges:**
- Many opcode tables are hand-maintained switch lists; missing new opcodes can silently block optimizations or hit `llvm_unreachable`.
- Instruction-size estimates must remain synchronized with pseudo expansion and LFI rewriting.
- NZCV transformations are correctness-sensitive: flag liveness, dead defs, branch/select condition operands, and intervening flag users/defs must stay exact.
- Address folding deliberately avoids changes that could prevent later `LDP/STP` formation or trigger slow subtarget-specific forms.
- Register copies in SME streaming regions avoid NEON unless SME-FA64 permits it; wrong availability checks could emit illegal instructions.
- Frame and unwind code mixes DWARF CFI, Windows SEH, scalable vector stack offsets, and SP alignment constraints, making regressions ABI-visible.

**Study notes:**
- Read this file alongside `AArch64InstrInfo.h`, TableGen opcode definitions, and frame-lowering code to understand operand indices and pseudo expansion contracts.
- For debugging branch behavior, trace `analyzeBranch` → `parseCondBranch` → `insertBranch` / `reverseBranchCondition`.
- For memory optimization issues, start with `getMemOpInfo`, then check `isCandidateToMergeOrPair`, `shouldClusterMemOps`, and `canFoldIntoAddrMode`.
- For ABI/unwind issues, focus on `emitFrameOffset`, `createDefCFA`, `createCFAOffset`, SEH pseudo handling, and stack protector expansion in `expandPostRAPseudo`.
- This chunk ends mid-`getAccumulationStartOpcode`; later accumulation/machine-combiner behavior is not visible here.

### Chunk 2: `chunk-a91d819b0c74-00002-of-00002`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64InstrInfo.cpp`

This chunk implements major late-codegen AArch64 instruction utilities: machine combiner pattern discovery/generation, conditional branch peepholes, machine outliner policy/frame construction, copy/immediate/value description helpers, stack probing, software-pipelining loop analysis, and target-specific machine-instruction verification.

Important symbols and behavior:
- `getFMAPatterns`, `getFMULPatterns`, `getFNEGPatterns` detect FP combine opportunities such as `FMUL+FADD/FSUB -> FMADD/FMSUB/FMLA/FMLS`, indexed vector multiply forms, and `FNEG(FMADD) -> FNMADD`.
- `isThroughputPattern` whitelists many scalar/vector FMA, MLA/MLS, indexed multiply, and gather-lane patterns as throughput-improving in loops.
- `getGatherLanePattern` and `generateGatherLanePattern` optimize serial NEON lane-load chains into split parallel loads plus `ZIP1v2i64`, guarded by min-size, lane completeness, one-use checks, addressing shape, and load-fold-barrier alias safety.
- `getMachineCombinerPatterns`, `getCombinerObjective`, and `genAlternativeCodeSequence` integrate AArch64-specific patterns with LLVM’s `MachineCombiner`.
- Helper generators include `genFusedMultiply`, `genIndexedMultiply`, `genFNegatedMAD`, `genMaddR`, `genSubAdd2SubSub`, and negation variants for accumulator/indexed forms.
- `optimizeCondBranch` folds `AND reg, pow2; CBZ/CBNZ` into `TBZ/TBNZ`, and folds `CSINC wzr/xzr, wzr/xzr; TBZ/TBNZ` into `Bcc` when NZCV is not clobbered.
- Serialization helpers expose AArch64 machine operand and memory operand target flags, including page/pageoff, GOT/TLS/prel/tagged, ARM64EC call-mangle, suppress-pair, and strided-access flags.
- Machine outliner support defines `MachineOutlinerClass`, MBB flags, candidate legality, call/frame cost modeling, LR-save strategies, return-address signing constraints, BTI/PAuth handling, CFI restrictions, stack fixups, outlined call insertion, and outlined frame construction.
- `buildClearRegister`, `isCopyInstrImpl`, `isCopyLikeInstrImpl`, `isAddImmediate`, and `describeLoadedValue` provide target-specific register clearing, copy recognition, add-immediate recognition, and debug/value tracking.
- `probedStackAlloc` emits a stack-probing loop using `SUB SP`, compare, volatile load from `[SP]`, and final `MOV SP, TargetReg`.
- `AArch64PipelinerLoopInfo`, `cloneInstr`, `getIndVarInfo`, and `analyzeLoopForPipelining` recognize simple single-block counted loops suitable for modulo scheduling/pipelining.
- `verifyInstruction` checks load/store immediate ranges and validates special operand encodings such as implicit zero immediates and `MSL #8/#16`.

Dependencies visible in the chunk:
- LLVM CodeGen infrastructure: `MachineInstr`, `MachineBasicBlock`, `MachineFunction`, `MachineRegisterInfo`, `TargetInstrInfo`, `TargetRegisterInfo`, `MachineMemOperand`, `LiveRegUnits`, `MachineOutliner`, `MachineModuleInfo`.
- AArch64 backend-generated symbols: `AArch64::*` opcodes/register classes/subregisters, `AArch64MachineCombinerPattern`, `AArch64_AM`, `AArch64II`, `AArch64FunctionInfo`, `AArch64Subtarget`, `AArch64FrameLowering`, `AArch64PAuth`.
- LLVM utilities: `SmallVector`, `DenseMap`, `SmallSet`, `SmallPtrSet`, `ArrayRef`, `std::optional`, `llvm::seq`, `enumerate`, `reverse`, `all_of`, `any_of`, `erase_if`.

Integration role:
- This is target-specific glue between generic LLVM machine optimizers and AArch64 instruction semantics. It decides which instruction sequences are legal/profitable to rewrite, constructs replacement machine instructions with correct register classes, kill flags, mem operands, MI flags, and deletion lists, and protects ABI-sensitive features such as LR, SP, CFI, BTI, and pointer authentication.

Risks and sharp edges:
- Combiner correctness depends on precise one-use, unique-def, flag, and register-class constraints; missed constraints can miscompile by changing FP contraction/NSZ semantics, kill liveness, or accumulator ordering.
- Gather-lane optimization is alias-sensitive; it only checks `isLoadFoldBarrier` while walking backward and depends on the search limit and complete lane-chain recognition.
- Outliner logic is ABI-heavy: LR availability, SP fixups, PAuth signing mode, BTI, CFI count, red zone, Windows CFI, section placement, and jump-table constraints all affect legality.
- `buildOutlinedFrame` contains an assert guarding repeated stack fixups, with comments noting prior unsafe cases.
- Branch folding must preserve NZCV semantics and register use counts; the CSINC fold explicitly checks condition flags are not written between producer and branch.
- `verifyInstruction` only validates specific operand classes and load/store immediates visible through `getMemOpInfo`; broader semantic legality is handled elsewhere.

Study notes:
- Read this chunk as several target hooks collected in one file rather than one linear subsystem.
- For machine combiner work, trace flow: `getMachineCombinerPatterns` -> pattern-specific matcher -> `genAlternativeCodeSequence`.
- For outliner work, trace: `getOutlinableRanges` -> `getOutliningTypeImpl` -> `getOutliningCandidateInfo` -> `insertOutlinedCall` / `buildOutlinedFrame`.
- For ABI-sensitive changes, focus on LR/SP/NZCV/PAuth/BTI handling before opcode selection details.
- For new AArch64 opcodes, likely touch points are pattern detection, replacement generation, throughput/objective classification, copy/value-description helpers, and `verifyInstruction` operand validation.
