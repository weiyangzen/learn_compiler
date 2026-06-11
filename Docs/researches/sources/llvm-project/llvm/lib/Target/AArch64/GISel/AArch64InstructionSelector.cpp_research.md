# Research: sources/llvm-project/llvm/lib/Target/AArch64/GISel/AArch64InstructionSelector.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/lib/Target/AArch64/GISel/AArch64InstructionSelector.cpp`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/AArch64/GISel/AArch64InstructionSelector.cpp/chunk-9e23ffa9ed52-00001-of-00002_research.md` |
| 2 | 262144-310869 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/AArch64/GISel/AArch64InstructionSelector.cpp/chunk-9e23ffa9ed52-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-9e23ffa9ed52-00001-of-00002`

## `sources/llvm-project/llvm/lib/Target/AArch64/GISel/AArch64InstructionSelector.cpp`

Partial view of LLVM’s AArch64 GlobalISel instruction selector. This file bridges generic `G_*` Machine IR into AArch64 opcodes, mixing TableGen-generated matching (`AArch64GenGlobalISel.inc`, `selectImpl`) with a large amount of hand-written fallback and optimization logic for cases the importer cannot express well.

**Purpose**
- Implements `AArch64InstructionSelector : InstructionSelector` for AArch64 GlobalISel.
- Performs three phases visible here: `preISelLower()` rewrites generic MIR into selector-friendly forms, `earlySelect()` handles profitable/manual patterns before TableGen, and `select()` does the main opcode selection plus many custom fallbacks.
- Handles scalar ALU, compares/branches, copies/extends/truncs, loads/stores, vector build/extract/shuffle ops, varargs setup, jump tables, TLS, pointer authentication, MOPS pseudos, and many AArch64 NEON intrinsics.

**Important symbols / configuration**
- Core members: `TM`, `STI`, `TII`, `TRI`, `RBI`, cached `MFReturnAddr`, and shared `MachineIRBuilder MIB`.
- `setupMF()` caches whether non-flag-setting conditional branches are allowed via `ProduceNonFlagSettingCondBr`, disabled under `SpeculativeLoadHardening`.
- Generated matcher integration:
  - `GET_GLOBALISEL_*` macros include predicates, temporaries, and `selectImpl`.
  - `selectImpl()` is the TableGen matcher; hand-written code wraps around it.
- Key helpers:
  - Register-class/bank mapping: `getRegClassForTypeOnBank`, `getMinClassForRegBank`, `getSubRegForClass`, `getMinSizeForRegBank`.
  - Copy/register repair: `selectCopy`, `copySubReg`, `getRegClassesForCopy`.
  - Compare/branch lowering: `emitCMP/CMN/TST`, `emitIntegerCompare`, `emitFPCompare`, `emitSelect`, `emitCSINC`, `emitCBZ`, `emitTestBit`.
  - Vector materialization and lane ops: `emitScalarToVector`, `emitNarrowVector`, `emitExtractVectorElt`, `emitLaneInsert`, `emitVectorConcat`, `emitConstantVector`.
  - Constant pool handling: `emitConstantPoolEntry`, `emitLoadFromConstantPool`.
- Visible target/config special cases:
  - Rejects `requiresStrictAlign()`.
  - Many paths assume addrspace(0), mostly 64-bit pointers.
  - Code model branches: `Small`, `Tiny`, `Large`.
  - Platform/ABI branches: Darwin vs AAPCS varargs, Mach-O TLS, Win64 calling-conv checks, ELF/Mach-O pointer-auth lowering.
  - Feature gates: `MOPS`, `FullFP16`, `RCPC`, `PAuth`, checked pointer arithmetic preservation.

**Dependencies**
- Tight coupling to LLVM CodeGen GlobalISel infrastructure: `MachineInstr`, `MachineIRBuilder`, `MachineRegisterInfo`, `GISelValueTracking`, `MIPatternMatch`, `GenericMachineInstrs`.
- AArch64 backend dependencies: `AArch64InstrInfo`, `AArch64RegisterInfo`, `AArch64RegisterBankInfo`, `AArch64Subtarget`, `AArch64AddressingModes`, target-specific pseudo/opcode enums.
- Uses IR-side constants/types/intrinsics for constant folding and intrinsic dispatch.
- Depends on helper utilities from `AArch64GlobalISelUtils.h` for constant/discriminator extraction and value tracking.

**Integration role**
- This is the backend choke point after legalization/regbankselect for AArch64 GlobalISel.
- It expects legal-ish MIR plus bank/type information, then constrains registers and replaces generic ops with concrete target instructions or pseudos for later expansion.
- It collaborates with later passes by intentionally emitting pseudos such as `MOVaddr`, `LOADgot`, `BR_JumpTable`, `MOPSMemory*Pseudo`, and pointer-auth pseudos instead of always fully lowering immediately.
- Many routines are profitability/legality shims compensating for gaps in imported SelectionDAG/TableGen patterns.

**Behavior and patterns worth studying**
- `select()` order matters:
  1. handle already-selected / PHI / COPY / debug cases,
  2. `preISelLower()`,
  3. `earlySelect()`,
  4. `selectImpl()`,
  5. hand-written opcode switch fallback.
- `preISelLower()` rewrites pointer-typed constants/loads/stores/dup/insert-vector-elt to integer forms to reuse existing patterns; also converts some `G_PTR_ADD` into `G_ADD`.
- `earlySelect()` contains high-value peepholes:
  - zero constants to `COPY WZR/XZR`,
  - `G_SHL` immediate to `UBFM`,
  - boolean-add compare folding to `CSINC`,
  - bitfield insert via `BFM`,
  - `G_FENCE` to `MEMBARRIER`/`DMB`.
- Branch selection is heavily optimized:
  - `G_BRCOND` tries to use feeding `G_ICMP`/`G_FCMP`.
  - Can emit `TBZ/TBNZ` or `CBZ/CBNZ` when SLH permits.
  - Falls back to compare + `Bcc`, or `ANDS`/`Bcc` for raw boolean conditions.
- Vector handling is largely manual and uses constant-pool loads, tuple-building (`REG_SEQUENCE`), lane inserts/extracts, and NEON-specific opcode tables.
- Intrinsic lowering is extensive, especially structured NEON loads/stores (`ld1/2/3/4*`, lane forms, replicate forms), plus pointer-auth and return/frame address intrinsics.

**Risks / limitations visible in this chunk**
- Highly stateful and monolithic: correctness depends on `MIB` insertion point/state, bank/type mutations, and recursive selection (`selectAndRestoreState`).
- Many silent `return false` paths mean unsupported MIR falls through to selector failure rather than graceful recovery.
- Numerous hard assumptions:
  - same-bank operands for many ops,
  - scalar width in `{32,64}` for many helpers,
  - fixed pointer/address-space expectations,
  - vector support often capped at 128 bits or specific lane widths.
- Debug-only assertions enforce invariants that production builds may rely on implicitly.
- Some transforms mutate MIR types/opcodes before full selection (`preISelLower`), which is powerful but risky if downstream assumptions drift.
- The file mixes legality, profitability, ABI, security, and code-model concerns; regression surface is broad.
- This chunk ends inside `selectPtrAuthGlobalValue`, so pointer-auth global lowering logic is incomplete here.

**Study notes**
- Read this as “TableGen matcher plus escape hatches,” not as a pure hand-written selector.
- Good anchor functions for understanding control flow: `setupMF()`, `preISelLower()`, `earlySelect()`, `select()`, `selectCopy()`, `selectCompareBranch()`.
- For AArch64 idioms, trace emitted helpers:
  - compare/select: `emitIntegerCompare`, `emitSelect`, `emitCSINC`
  - bit tests: `emitTestBit`, `getTestBitReg`
  - vector constants/builds: `emitConstantVector`, `selectBuildVector`
  - load/store addressing: `selectLoadStoreUIOp`, `selectAddrModeIndexed`
- Much of the complexity comes from preserving profitable AArch64 idioms that generic MIR does not model directly.

### Chunk 2: `chunk-9e23ffa9ed52-00002-of-00002`

## `sources/llvm-project/llvm/lib/Target/AArch64/GISel/AArch64InstructionSelector.cpp`

This chunk implements AArch64 GlobalISel instruction-selection helpers, mostly for address modes, immediate encodings, shifted/extended register operands, fixed-point SIMD operands, pointer-authenticated globals, and PHI register-bank cleanup.

Important symbols and behavior:

- Pointer-auth global selection recognizes `G_PTR_ADD`, `G_GLOBAL_VALUE`, and `AArch64::G_ADD_LOW`, classifies references with `STI.ClassifyGlobalReference`, and emits `MOVaddrPAC`, `LOADgotPAC`, or `LOADauthptrstatic`.
- `SelectTable` lowers table lookup forms by building a Q tuple with `createQTuple`, selecting opcode by vector type, then constraining operands.
- Immediate selectors include `selectShiftA_32/64`, `selectShiftB_32/64`, `selectArithImmed`, `selectNegArithImmed`, and `select12BitValueWithLeftShift`.
- Addressing-mode selectors include `selectAddrModeXRO`, `selectAddrModeWRO`, `selectAddrModeIndexed`, `selectAddrModeUnscaled`, `selectAddrModeRegisterOffset`, `selectAddrModeShiftedExtendXReg`, and `tryFoldAddLowIntoImm`.
- Register operand selectors include `selectShiftedRegister`, `selectArithExtendedRegister`, `selectExtractHigh`, and helpers `getExtendTypeForInst`, `moveScalarRegClass`, `isWorthFoldingIntoExtendedReg`.
- Fixed-point vector conversion support is handled by `selectCVTFixedPointVecBase`, `selectCVTFixedPointVec`, `selectCVTFixedPosRecipOperandVec`, and renderer wrappers.
- Renderers convert matched constants into encoded operands: logical immediates, FP immediates, UBSan trap immediates, trunc immediates, and SIMD modified immediates.
- `processPHIs` and `fixupPHIOpBanks` repair heterogenous GPR/FPR bank operands for narrow scalar `G_PHI`s by inserting cross-bank copies.

Dependencies visible in the chunk:

- LLVM GlobalISel APIs: `MachineInstr`, `MachineOperand`, `MachineRegisterInfo`, `MachineIRBuilder`, `MachineInstrBuilder`, `InstructionSelector::ComplexRendererFns`.
- AArch64 target APIs and enums: `AArch64`, `AArch64_AM`, `AArch64II`, `AArch64RegisterBankInfo`, `AArch64Subtarget`, `AArch64TargetMachine`.
- Generic opcodes: `G_PTR_ADD`, `G_CONSTANT`, `G_GLOBAL_VALUE`, `G_SHL`, `G_MUL`, `G_ZEXT`, `G_SEXT`, `G_ANYEXT`, `G_AND`, `G_FRAME_INDEX`, `G_PHI`, etc.
- LLVM utilities: `APInt`, `APFloat`, `SmallVector`, `std::optional`, `Log2_32`, `llvm::has_single_bit`, `all_of`.

Integration role:

- These helpers are called by generated or hand-written GlobalISel patterns to render AArch64 machine operands and choose legal/profitable target forms.
- The address-mode code decides when generic pointer arithmetic can be folded into AArch64 load/store operands.
- The immediate renderers bridge generic constants to AArch64 encoding-specific operands.
- PHI bank repair runs over a `MachineFunction` before final selection constraints require consistent register-bank usage.
- The file ends with `createAArch64InstructionSelector`, the factory used to instantiate this selector for the AArch64 backend.

Risks and edge cases:

- Profitability decisions are intentionally heuristic: folding depends on use count, opt-size, memory-only uses, and `STI.hasAddrLSLSlow14()`.
- Pointer-auth global handling has fatal errors for weak ptrauth globals with offsets or address discrimination.
- Several selectors assume specific operand shapes after opcode checks; malformed MIR or unexpected generic forms can fail matching or hit asserts.
- `selectAddrModeIndexed` has a Darwin-specific PRFM relocation exception.
- `tryFoldAddLowIntoImm` only handles small code model `ADRP + G_ADD_LOW` and rejects TLS or under-aligned globals.
- `isDef32` conservatively excludes copies, bitcasts, truncs, and PHIs because they may not zero high bits.
- `fixupPHIOpBanks` inserts copies after PHIs in defining blocks; placement correctness is important for MIR validity.

Study notes:

- This chunk is useful for understanding how GlobalISel maps generic pointer arithmetic into AArch64’s rich addressing modes.
- Pay close attention to the renderer lambdas: they do not emit instructions themselves, but add operands to instructions selected elsewhere.
- The `isWorthFoldingIntoExtendedReg` family is the key profitability gate for avoiding repeated computation when folding shifts/extensions.
- Address selectors distinguish scaled unsigned immediates, unscaled signed immediates, X-register offsets, and W-register extended offsets.
- The code frequently looks through copies/constants but remains conservative when an immediate, one-def property, or register bank is uncertain.
