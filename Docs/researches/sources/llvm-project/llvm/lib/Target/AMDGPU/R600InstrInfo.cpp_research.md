# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/R600InstrInfo.cpp

Source group: `group-006453-2bc8ebd31b92`
Grouped report: `Docs/researches/groups/group-006453-2bc8ebd31b92_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/R600InstrInfo.cpp`
- Purpose: target instruction semantics/utilities layer: classification, branch handling, predication, clause/read-port validation, indirect addressing expansion, instruction builders, and flag manipulation.
- Key areas:
  - Classification helpers: `isVector`, `isCubeOp`, `isALUInstr`, `hasInstrModifiers`, `isLDSInstr`, `isLDSRetInstr`, cache-use queries, `mustBeLastInClause`.
  - Register-copy logic: scalar `MOV` or per-subreg vector copy expansion in `copyPhysReg`.
  - Clause/resource validation:
    - `getSrcs`, `ExtractSrcs`, `fitsConstReadLimitations`
    - swizzle search via `isLegalUpTo`, `FindSwizzleForVectorSlot`, `fitsReadPortLimitations`
    - models bank/channel restrictions and special handling for `OQAP`, literals, const banks, and Trans slot swizzles.
  - Branch/predication:
    - `analyzeBranch`, `insertBranch`, `removeBranch`
    - `isPredicated`, `isPredicable`, `PredicateInstruction`, `reverseBranchCondition`
    - links predicate-setting `PRED_X` to `JUMP_COND` and clause opcode `CF_ALU_PUSH_BEFORE`.
  - Post-RA pseudo expansion:
    - generic register loads/stores via indirect addressing
    - `R600_EXTRACT_ELT_V*` / `R600_INSERT_ELT_V*`
    - uses `MOVA_INT_eg` + relative `MOV` sequences.
  - Builders/utilities: `buildDefaultInstruction`, `buildSlotOfVectorInstruction`, `buildMovImm`, `buildMovInstr`, operand lookup/setters, flag accessors.
- Dependencies: generated instr info tables, `R600RegisterInfo`, `R600FrameLowering`, TSFlags from TableGen, numerous register classes and op-name enums.
- Integration role: central “mechanics” library used by lowering, pseudo-expansion, packetization, and final MIR preparation.
- Risks:
  - `isReductionOp` currently returns `false`, so any intended reduction-op support is absent in this subset.
  - Branch logic assumes nearby predicate setters and particular clause forms.
  - `buildDefaultInstruction` bakes operand ordering/defaults; it must stay synchronized with TableGen operand layouts.
  - Swizzle/read-port legality logic is complex and target-specific; easy source of latent scheduling bugs.
- Study notes: focus on `buildDefaultInstruction` plus flag helpers first, because many other files build/patch instructions through this API.
