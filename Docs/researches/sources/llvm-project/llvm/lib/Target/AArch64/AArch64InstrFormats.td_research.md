# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64InstrFormats.td

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/lib/Target/AArch64/AArch64InstrFormats.td`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/AArch64/AArch64InstrFormats.td/chunk-7cebe0685a60-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/AArch64/AArch64InstrFormats.td/chunk-7cebe0685a60-00002-of-00003_research.md` |
| 3 | 524288-533195 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/AArch64/AArch64InstrFormats.td/chunk-7cebe0685a60-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-7cebe0685a60-00001-of-00003`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64InstrFormats.td` (partial chunk)

Purpose: this chunk is the AArch64 backend’s core TableGen “format library.” It defines reusable instruction/operand classes, pattern fragments, immediate encoders, alias helpers, and large families of instruction templates that later `.td` files instantiate into concrete AArch64, SVE/SME, FP, system, load/store, and AdvSIMD instructions.

Important symbols/configuration:
- `AArch64Inst`, `Pseudo`, `EncodedI`, `I`: base instruction hierarchy. `AArch64Inst` carries the 32-bit `Inst` encoding, `Unpredictable`/`SoftFail`, namespace, `Format`, and packed `TSFlags` for SVE/SME-specific metadata (`DestructiveInstType`, `FalseLanes`, `SMEMatrixType`, `ElementSize`, `isWhile`, `isPTestLike`).
- Operand/parser building blocks: many `AsmOperandClass` and `Operand` defs encode parser, printer, decoder, and predicate behavior for labels, immediates, shifts, extends, logical immediates, vector indexes, barrier/system operands, and memory addressing modes. Examples: `LogicalImm32Operand`, `AddSubImmOperand`, `UImmScaledMemoryIndexed`, `MemXExtend64Operand`.
- Selection/pattern helpers: `ComplexPattern`, `PatFrag`, `SDNodeXForm`, and GI equivalents (`GIComplexOperandMatcher`, `GISDNodeXFormEquiv`, `GICustomOperandRenderer`) bridge SelectionDAG and GlobalISel. Examples: `extract_high_*`, `am_indexed*`, `ro_*indexed*`, `logical_imm*_XFORM`, `fpimm*XForm`.
- Major instruction template families visible here:
  - system/control flow: `BaseSystemI`, `MRSI`, `MSRI`, `BranchCond`, `CmpBranch`, `TestBranch`, `BImm`
  - integer ALU: `AddSub`, `AddSubS`, `LogicalImm`, `LogicalReg`, `BitfieldImm`, `ExtractImm`, `Div`, `Shift`, `MulAccum`
  - address generation / memory: `ADRI`, `LoadUI`, `StoreUI`, `LoadUnscaled`, `Load/Store{Pre,Post}Idx`, pair/exclusive/acquire/release/memtag families
  - FP/scalar SIMD: `FPToInteger*`, `IntegerToFP*`, `FPConversion`, `FPMoveImmediate`, `FPComparison`, `FPCondSelect`
  - AdvSIMD vector families: `BaseSIMDThreeSameVector`, `BaseSIMDTwoSameVector`, plus many multiclasses for integer/FP/vector-long/dot/FP8 forms.

Dependencies and integration role:
- Relies heavily on LLVM TableGen primitives (`Instruction`, `Operand`, `RegisterOperand`, `PatFrag`, `ComplexPattern`, `InstAlias`, `ImmLeaf`, `TImmLeaf`, `SDNodeXForm`).
- Encapsulation assumes backend C++ support functions exist with matching names, e.g. `SelectAddrModeIndexed64`, `getAdrLabelOpValue`, `DecodeAddSubImmShift`, `AArch64_AM::encodeLogicalImmediate`, `AArch64BTIHint::lookupBTIByEncoding`.
- Connects parser/disassembler/MC encoding with instruction selection and scheduling in one place: classes simultaneously define asm syntax, binary bit layout, predicates, decoder hooks, aliases, SelectionDAG patterns, GlobalISel equivalents, and sched classes like `WriteLD`, `WriteI`, `WriteFCvt`.
- This is infrastructure, not final opcode inventory: later AArch64 `.td` files instantiate these templates with concrete opcodes and predicates.

Risks / sharp edges:
- Encoding ambiguity is actively managed but fragile: many classes depend on exact bit placement, reserved-bit handling, or post-encode fixups (`fixMulHigh`, `fixLoadStoreExclusive`, `fixOneOperandFPComparison`).
- Alias/decoder overlap is common and explicitly noted, e.g. `MSRpstate*` vs `MSRI`, `PRFM` vs `RPRFM`, `hint` aliases like `BTI`/`PSB`; incorrect decoder ordering can change disassembly behavior.
- `Unpredictable`/`SoftFail` fields matter for architecturally reserved encodings; missing them would silently accept bad encodings.
- Selection is duplicated across SDAG and GISel; adding a new operand or transform usually needs both classic and `gi_*` definitions to stay consistent.
- Several immediate forms encode scaled or transformed values (`UImmS*XForm`, `SImmS*XForm`, logical immediate encoding). Bugs here would manifest as correct syntax but wrong machine code.

Study notes:
- Read top-down: base instruction metadata -> operand classes -> addressing modes -> instruction families. The file is designed as a toolkit.
- Multiclasses are the key abstraction: understand one family like `AddSub` or `LoadUI`, then map how width, register class, predicates, and aliases expand into many instructions.
- Track three planes at once for each definition: asm/parser behavior, binary encoding fields, and selection pattern(s).
- The visible chunk already spans generic A64, system instructions, FP, exclusive memory, MTE, and early AdvSIMD; later chunks likely continue the same pattern with more specialized vector/SVE/SME forms.

### Chunk 2: `chunk-7cebe0685a60-00002-of-00003`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64InstrFormats.td`

Partial TableGen view defining many reusable AArch64 instruction-format classes and multiclasses, mostly for AdvSIMD/NEON plus later architecture extensions. It encodes instruction bit layouts, operands, asm syntax, scheduling classes, predicates, aliases, and SelectionDAG patterns.

Purpose:
- Provides format templates for AArch64 SIMD vector/scalar instructions, indexed-element forms, shifts, loads/stores, crypto, atomics, MOPS, CSSC, LRCPC3, ITE, THE/RCW, LSE128, SYSINSTR128, CPA, and compare-branch encodings.
- Bridges LLVM IR/SelectionDAG nodes and target intrinsics to concrete AArch64 machine instructions via `Pat`, `Intrinsic`, `SDPatternOperator`, and `InstAlias`.

Important symbols and patterns:
- SIMD base classes: `BaseSIMDMixedTwoVector`, `BaseSIMDCmpTwoVector`, `BaseSIMDFPCvtTwoVector`, `BaseSIMDDifferentThreeVector`, `BaseSIMDThreeScalar`, `BaseSIMDTwoScalar`, `BaseSIMDIndexed`, `BaseSIMDVectorShift`.
- Tied-output variants use constraints like `"$Rd = $dst"` for destructive/accumulating forms.
- Predicate gating is pervasive: `HasNEON`, `HasFullFP16`, `HasAES`, `HasRDM`, `HasComplxNum`, `HasLSE`, `HasLSFE`, `HasLSUI`, `HasTHE`, `HasD128`, `HasV8_7a`, `HasITE`, and streaming-safety predicates.
- FP operations usually set `mayRaiseFPException = 1` and `Uses = [FPCR]`; FP8-related forms additionally use `FPMR` and sometimes `mayLoad = 1`.
- Many high-half or “2” SIMD forms are emitted through explicit `Pat` rules using `concat_vectors`, `INSERT_SUBREG`, `IMPLICIT_DEF`, and `extract_high_*`.
- Indexed lane forms manually map index bits into instruction fields, commonly `Inst{21}`, `Inst{20}`, and `Inst{11}`.
- Load/store multiclasses generate no-index and post-index AdvSIMD forms plus aliases for layout-qualified syntax and immediate post-index forms via `XZR`.

Dependencies:
- Relies on TableGen base classes and operands defined elsewhere: `I`, `Sched`, register classes/operands such as `V64`, `V128`, `FPR32`, `GPR64sp`, vector-list operands, index operands, immediate operands, and scheduling resources like `WriteVq`, `WriteVd`, `WriteAtomic`.
- Depends on AArch64-specific DAG nodes/intrinsics such as `AArch64duplane*`, `AArch64dup`, `AArch64ext`, `int_aarch64_neon_*`, atomic PatFrags, and crypto/FP intrinsic nodes.
- Decoder and parser hooks are named but not defined here, for example `DecodeModImmInstruction`, `DecodeCPYMemOpInstruction`, `DecodeSETMemOpInstruction`, and complex-rotation parser/printer methods.

Integration role:
- This file is infrastructure for generated assembler, disassembler, instruction selector, and MC layer behavior.
- Instruction definitions elsewhere can instantiate these multiclasses to avoid repeating encodings for each mnemonic.
- The alias definitions normalize accepted assembly spellings into canonical instruction records.
- Pattern definitions determine when LLVM codegen selects specialized AArch64 instructions for vector math, atomics, loads/stores, crypto, and newer architectural features.

Risks:
- Bitfield mistakes are high impact: a wrong `Inst{}` assignment silently creates incorrect encodings or decoder conflicts.
- Predicate mistakes can expose unsupported instructions or hide legal ones, especially for FP16, SME streaming-safe forms, crypto, LSE/THE, and newer Armv9 features.
- Tied operand constraints must match actual instruction semantics; wrong constraints can corrupt register allocation or produce invalid destructive forms.
- Alias priority values and near-duplicate asm strings can affect assembler parsing unexpectedly.
- Selection patterns using `bitconvert`, `extract_high_*`, `SUBREG_TO_REG`, or transformed immediates are fragile because type or lane mismatches may select wrong instructions.
- Several classes use empty scheduling `Sched<[]>` or FIXME comments, indicating incomplete scheduling modeling for newer operations.

Study notes:
- Read this as a library of instruction templates, not final mnemonic definitions.
- For any concrete instruction, trace from its `defm` instantiation to the relevant base class to understand encoding, predicates, asm syntax, and DAG selection.
- Pay special attention to `Q`, `U`, `size`, `opc`, and lane-index bit plumbing; these fields are the core of most encodings here.
- For loads/stores and atomics, verify `mayLoad`, `mayStore`, `hasSideEffects`, writeback constraints, and alias forms together.

### Chunk 3: `chunk-7cebe0685a60-00003-of-00003`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64InstrFormats.td`

This chunk defines AArch64 TableGen instruction-format building blocks, aliases, and pseudos for compare-and-branch forms plus several newer architectural extension encodings.

Purpose:
Defines reusable `class` and `multiclass` templates that later instruction definitions can instantiate for AArch64 encodings, assembler syntax, aliases, scheduling metadata, and feature predicates.

Important symbols/configuration:
- `CmpBranchImmediate`, `CmpBranchImmediateAlias`, `CmpBranchRegisterAlias`: generate 32-bit/64-bit compare-and-branch instruction variants and assembler aliases using `!cast<Instruction>` / `!cast<Operand>`.
- `CmpBranchRegisterPseudo`, `CmpBranchExtRegisterPseudo`, `CmpBranchImmediatePseudo`: pseudo branch instructions marked `isBranch = 1` and `isTerminator = 1`, scheduled as `WriteBr`.
- `TokenAlias<".4B", ".4b">` etc.: permits uppercase vector size suffixes as aliases for lowercase forms.
- `BaseAtomicFPLoad` / `AtomicFPLoad`: FEAT Armv9.6 atomic floating-point load-format templates for `FPR64`, `FPR32`, and `FPR16`.
- `BaseAtomicFPStore` / `AtomicFPStore`: matching atomic floating-point store-format templates.
- `BaseSIMDThreeSameVectorFP8MatrixMul` / `SIMDThreeSameVectorFP8MatrixMul`: FP8 matrix multiply vector templates with patterns for `v8f16` and `v4f32`, gated by `[HasNEON, HasF8F16MM]` or `[HasNEON, HasF8F32MM]`.
- `SHUHInst`, `SHUH`, `STCPHInst`: Contention Management Hints / `FEAT_CMH` encodings.
- `TCHANGERegInst`, `TCHANGEImmInst`, `TENTERInst`, `TEXITInst`: Permission Overlays Extension 2 / `FEAT_S1POE2` encodings, including aliases that omit the `nb` hint operand by defaulting it to `0`.

Dependencies:
Uses LLVM TableGen target classes and operands visible by name only in this chunk, including `I`, `Pseudo`, `Sched`, `InstAlias`, `RegisterClass`, `ImmLeaf`, `GPR32`, `GPR64`, `GPR64sp`, `FPR16`, `FPR32`, `FPR64`, `V128`, `ccode`, `am_brcmpcond`, `simm8_32b`, `imm0_127`, `TIndexhint_op`, `CMHPriorityHint_op`, and feature predicates such as `HasNEON`, `HasF8F16MM`, `HasF8F32MM`.

Integration role:
These are not final standalone instruction declarations in most cases; they are format templates consumed elsewhere in AArch64 TableGen files. They drive instruction encoding bit layouts, assembler/disassembler aliases, SelectionDAG pattern matching, branch properties, and scheduling annotations used by LLVM’s AArch64 backend.

Risks:
- Bitfield assignments are ABI/toolchain critical; a single incorrect `Inst{}` range or constant silently changes machine encoding.
- Alias definitions rely on generated names like `insn # "Wri"` and operand names like `imm_ty # "_32b"`; naming mismatches will fail TableGen generation or produce missing aliases.
- Pseudo branch metadata must stay accurate because `isBranch` / `isTerminator` affect control-flow modeling.
- `Unpredictable{16-12}` marks reserved/unpredictable fields for some immediate forms; changing these constraints can affect assembler validation and disassembly behavior.
- Feature predicates on FP8 matrix multiply variants are essential to prevent instructions from being selected or accepted without architectural support.

Study notes:
This chunk is a good example of how LLVM models AArch64 instruction families compactly: base classes encode raw bit layouts, multiclasses fan out register-size or element-size variants, aliases define accepted assembly spellings, and pseudos expose compiler-internal forms that may later lower to real encodings.
