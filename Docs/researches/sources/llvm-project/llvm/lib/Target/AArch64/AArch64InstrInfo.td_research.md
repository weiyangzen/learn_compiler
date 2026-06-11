# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64InstrInfo.td

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/lib/Target/AArch64/AArch64InstrInfo.td`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/AArch64/AArch64InstrInfo.td/chunk-8aa65d871b4b-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/AArch64/AArch64InstrInfo.td/chunk-8aa65d871b4b-00002-of-00003_research.md` |
| 3 | 524288-608428 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/AArch64/AArch64InstrInfo.td/chunk-8aa65d871b4b-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-8aa65d871b4b-00001-of-00003`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64InstrInfo.td`

This chunk is the opening and large central portion of LLVM’s TableGen instruction description for AArch64. It defines subtarget predicates, SelectionDAG node types, pattern fragments, instruction aliases, pseudos, and many concrete instruction families used by the AArch64 backend for code generation, assembly parsing/disassembly, and instruction selection.

**Purpose and integration role**

- Establishes feature gates such as `HasV8_0a`, `HasSVE`, `HasSME`, `HasPAuth`, `HasMTE`, `HasLSUI`, `HasGCS`, etc., mapping C++ `AArch64Subtarget` queries to assembler predicates.
- Defines AArch64-specific `SDNode`s such as `AArch64call`, `AArch64brcond`, `AArch64csel`, `AArch64adrp`, `AArch64LOADgot`, `AArch64tlsdesc_callseq`, `AArch64stg`, `AArch64ldp`, and many vector/crypto/arithmetic nodes.
- Provides instruction-selection patterns from LLVM IR / SelectionDAG operations and intrinsics to AArch64 instructions.
- Includes format definition files:
  - `AArch64InstrFormats.td`
  - `SVEInstrFormats.td`
  - `SMEInstrFormats.td`
- Defines many pseudos expanded later by backend code, including call stack adjustment, stack probing, jump-table dispatch, pointer-authentication sequences, TLS descriptor calls, HWASAN checks, KCFI checks, and MTE tagging loops.

**Important symbols and configuration**

- `AssemblerPredicateWithAll` wraps feature predicates with `FeatureAll` support.
- Streaming-mode-sensitive predicates are prominent:
  - `HasSME`
  - `HasSME2`
  - `HasSVE_or_SME`
  - `HasNonStreamingSVE_or_SME2`
  - `HasNEONandIsStreamingSafe`
- Function-level predicates under `let RecomputePerFunction = 1` include:
  - `ForCodeSize`
  - `UseSTRQro`
  - `TailCallX16X17`, `TailCallX17`, `TailCallNotX16`, `TailCallAny`
  - `SLSBLRMitigation`
  - `OptimizedGISelOrOtherSelector`
- ABI/security-relevant pseudos and instructions include:
  - `PAUTH_PROLOGUE`, `PAUTH_EPILOGUE`
  - `BLRA`, `BRA`, `AUTx16x17`, `AUTxMxN`, `PAC`, `AUTPAC`
  - `AUTH_TCRETURN`, `AUTH_TCRETURN_BTI`
  - `BR_JumpTable`
  - `KCFI_CHECK`
  - `HWASAN_CHECK_MEMACCESS*`
  - `TLSDESC_CALLSEQ`, `TLSDESC_AUTH_CALLSEQ`
- Memory and endian-sensitive patterns distinguish little-endian vector `LDR/STR` use from big-endian cases, often guarded by `IsLE`.

**Dependencies visible in the chunk**

- Relies on TableGen classes/multiclasses from included format files, for example `AddSub`, `LoadUI`, `StoreUI`, `BranchReg`, `SystemNoOperands`, `SIMDThreeSameVectorDot`, `CompareAndSwap`, and many others.
- Relies on feature definitions such as `FeatureSVE`, `FeatureSME`, `FeaturePAuth`, `FeatureMTE`, etc., which are referenced but not defined in this chunk.
- Relies on C++ backend hooks through predicate strings and pattern predicates, including `AArch64Subtarget`, `AArch64FunctionInfo`, `CurDAG`, `MaskedLoadSDNode`, `MaskedStoreSDNode`, and `MaskedGatherScatterSDNode`.

**Risks and sharp edges**

- Feature predicates must stay synchronized with subtarget methods and architectural availability. A mismatch can accept illegal assembly, reject valid assembly, or select instructions for unsupported CPUs.
- Streaming SVE/SME predicates are subtle; some instructions are legal in streaming mode only under specific feature combinations.
- Pointer authentication and BTI tail-call register constraints encode ABI/security assumptions around `x16`, `x17`, `LR`, and `SP`; mistakes here could affect control-flow integrity.
- Endianness-specific vector load/store patterns intentionally avoid some direct `LDR/STR` selections on big-endian targets.
- Many pseudos declare `Size`, `Defs`, `Uses`, side effects, and duplicability constraints. These values matter for scheduling, branch relaxation, unwind/security sequences, and late expansion.
- Several aliases intentionally parse newer mnemonic forms even without the feature, but only emit them when feature predicates are enabled; this is compatibility-sensitive.

**Study notes**

- Read this file as the backend’s declarative contract between LLVM IR/DAG nodes, AArch64 machine instructions, assembler syntax, and subtarget feature gating.
- The early sections define vocabulary: predicates, `SDTypeProfile`s, `SDNode`s, and `PatFrag`s.
- The later sections define concrete instruction families: system instructions, move immediates, arithmetic, logical ops, branches, loads/stores, atomics, MTE, pointer authentication, and crypto/vector extensions.
- For any instruction-selection issue, trace from the `Pat` or intrinsic pattern to the concrete instruction/multiclass, then check the surrounding `Predicates`, `Defs/Uses`, and pseudo-expansion comments.

### Chunk 2: `chunk-8aa65d871b4b-00002-of-00003`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64InstrInfo.td`

This TableGen chunk defines a large part of AArch64 instruction selection and assembly/disassembly surface for atomics, scalar FP, Advanced SIMD/NEON, crypto, vector load/store structure ops, and late compiler pseudo patterns. It maps LLVM SelectionDAG/GlobalISel nodes and AArch64 intrinsics onto concrete AArch64 instruction records, aliases, pseudos, and complex selection patterns.

Important symbols and configuration include instruction families such as `LDAXP`, `STLXP`, `FCVT*`, `SCVTF`, `UCVTF`, `FMOV`, `FRINT*`, `FADD/FDIV/FMUL`, `FCMP/FCCMP/FCSEL`, `ABS/ADD/SUB/CM*`, `FMLA/FMLS`, `LD1/ST1`, AES/SHA instructions, and many pattern multiclasses. Feature gating is central: visible predicates include `HasLOR`, `HasLSUI`, `HasFPRCVT`, `HasFullFP16`, `HasFPARMv8`, `HasNEON`, `HasNEONandIsFPRCVTStreamingSafe`, `HasFRInt3264`, `HasBF16`, `HasLUT`, `HasAES`, `HasFuseAES`, `HasSHA2`, `HasRDM`, `IsBE`, `UseWzrToVecMove`, `NotForCodeSize`, and `UseAlternateSExtLoadCVTF32`. These predicates control both instruction availability and legality of optimized patterns under architectural extensions and streaming-mode constraints.

The chunk depends heavily on definitions from surrounding AArch64 TableGen files: register classes like `GPR32`, `GPR64`, `GPR64sp`, `FPR16/32/64/128`, `V64`, `V128`, `ZPR`; operand classes like `VectorIndex*`, `vecshiftR*`, `uimm12s*`, `simm9`; multiclasses such as `FPToIntegerUnscaled`, `SIMDThreeSameVector`, `SIMDLd1Multiple`, `SIMDModifiedImmVectorShift`; and DAG nodes/intrinsics such as `AArch64vshl`, `AArch64dup`, `int_aarch64_neon_*`, `any_fp_to_sint`, `fp_to_sint_sat_gi`, `vecreduce_*`, and `AArch64movi_*`.

Its integration role is backend-critical. These records feed LLVM TableGen to generate AArch64 instruction descriptors, matcher tables, aliases, scheduling metadata hooks, GlobalISel import rules, and SelectionDAG patterns. The file bridges IR-level operations and target intrinsics to machine instructions, often choosing specialized NEON forms to avoid GPR/FPR transfers, selecting fixed-point conversion encodings, recognizing vector reductions, using lane insert/extract instructions, and materializing constants with `FMOV`, `MOVI`, or `MOVID`.

Notable pseudos include rematerializable zero FP moves (`FMOVH0/S0/D0`), Windows unwind opcodes (`SEH_*`), EH returns (`CLEANUPRET`, `CATCHRET`), homogeneous prolog/epilog pseudos, `F128CSEL`, AES fusion pseudos (`AESMCrrTied`, `AESIMCrrTied`), and bitwise-select pseudo `BSP`. These are not plain ISA encodings; they require custom inserters, expansion, or later lowering.

Risks are mostly matcher correctness and feature leakage. Many patterns overlap by type, predicate, and complexity; incorrect `AddedComplexity`, missing predicates, or wrong subregister index can silently select illegal or suboptimal code. FP conversion patterns are especially sensitive because AArch64 `FCVT*` saturates in cases where generic IR nodes may have distinct semantics. Streaming-mode predicates around FPR conversion matter for SME/SVE correctness. Lane-index transforms such as `VectorIndexStoH`, `VectorIndex_x2`, and `AdjustExtImm` are small but ABI-codegen-critical. Big-endian-specific post-store patterns and Windows SEH pseudos are platform-sensitive.

Study notes: read this chunk as declarative instruction-selection logic, not normal executable code. Track each `defm` back to its multiclass to understand the final emitted instruction names and operands. For a new conversion/vector pattern, compare scalar, vector, FP16/BF16, GlobalISel, and streaming-safe variants together. For debugging generated code, search by final instruction name such as `FCVTZSv1i32`, `LD1Rv4s`, or `SQRDMLAH`, then inspect nearby `Pat` rules and predicates that could match before or after it.

### Chunk 3: `chunk-8aa65d871b4b-00003-of-00003`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64InstrInfo.td`

This chunk is a late, pattern-heavy portion of AArch64 TableGen instruction selection. It maps LLVM DAG/custom AArch64 nodes and intrinsics to concrete AArch64/AdvSIMD instructions, pseudos, aliases, and feature-gated architecture-extension encodings.

Purpose:
- Defines selection patterns for scalar/vector shifts, traps, bitcasts, vector extracts/inserts, pairwise reductions, dot products, nontemporal stores, tail calls, LS64, MOPS, pointer authentication, newer Arm architectural extensions, FP8 operations, checked pointer arithmetic, compare-and-branch, LSFE atomics, and final included AArch64 sub-instruction files.
- Much of the code is not instruction definitions from scratch, but `Pat`, `PatFrag`, `OutPatFrag`, `multiclass`, and feature-gated `defm` glue connecting legalized IR/DAG forms to existing instruction classes.

Important symbols and configuration:
- Trap lowering:
  - `(trap)` -> `BRK 1`
  - `(debugtrap)` -> `BRK 0xF000`
  - `ubsan_trap_xform`, `gi_ubsan_trap_xform`, `ubsan_trap_imm` encode UBSan trap kinds by OR-ing the trap kind with `'U' << 8`.
- Vector multiply/high and saturating multiply:
  - `mulhs`/`mulhu` for `v16i8`, `v8i16`, `v4i32` use `SMULL`/`UMULL`, `SMULL2`/`UMULL2`, then `UZP2`.
  - `AArch64sqdmulh` maps to `SQDMULH*`.
- Bitcast handling is extensive and endian-sensitive:
  - Little-endian mostly uses direct register-class copies or identity casts.
  - Big-endian inserts `REV16`, `REV32`, `REV64`, and sometimes `EXTv16i8` to preserve lane ordering.
  - The large comment explains why LD1/ST1 lane byte-swapping makes bitcasts non-free on BE.
- Pairwise operations:
  - `PairwiseUZPBinOp` and `PairwiseZIPBinOp` recognize `uzp/zip` shuffle forms feeding add/min/max/fadd and replace them with `ADDP`, `FADDP`, `UMAXP`, `UMINP`, `SMAXP`, `SMINP`, `FMAXP`, `FMINP`.
  - Some special patterns prefer `ADDP Rn, Rn` and extract low subregisters.
- Nontemporal stores:
  - Feature predicates: `[IsLE, NotForCodeSize]`.
  - Uses `STNP*` because there is no single-input non-temporal store.
  - Patterns are coordinated with `LowerNTStore` and `isLegalNTStore` in `AArch64ISelLowering.cpp`.
- Tail-call pseudos:
  - `TCRETURNdi`, `TCRETURNri`, `TCRETURNriALL`, `TCRETURNrix16x17`, `TCRETURNrix17`, `TCRETURNrinotx16`.
  - Selection depends on `TailCallAny`, `TailCallX16X17`, `TailCallX17`, and `TailCallNotX16`.
- Dot-product recognition:
  - `dot_v4i8`, `dot_v8i8`, `dot_v16i8` detect scalarized multiply-add reductions and select `SDOT`/`UDOT`.
  - Requires `HasDotProd`.
- LS64 support:
  - Custom DAG nodes `LS64_BUILD` and `LS64_EXTRACT`.
  - `LD64B`, `ST64B`, `ST64BV`, `ST64BV0` under `HasLS64`.
  - Uses `GPR64x8Class` and subregister indices `x8sub_0` through `x8sub_7`.
- MOPS support:
  - Real instructions: `CPYFP`, `CPYFM`, `CPYFE`, `CPYP`, `CPYM`, `CPYE`, `SETP`, `SETM`, `SETE`.
  - Tagging variants require `HasMOPS` plus `HasMTE`.
  - Pseudos model three-instruction sequences with `Size = 12`, NZCV effects, memory effects, and tied outputs.
- New architecture-extension blocks:
  - `HasCLRBHB`: `clrbhb` alias for `HINT 22`.
  - `HasCSSC`: scalar `ABS`, `CNT`, `CTZ`, `SMAX`, `SMIN`, `UMAX`, `UMIN`.
  - `RPRFM`: range prefetch with explicit encoding and fallback decoder namespace.
  - `HasLSE128`: 128-bit atomic pair operations like `SWPP`, `LDCLRP`, `LDSETP`.
  - `HasRCPC3`: `STILP`, `LDIAPP`, `STLR`, `LDAPR`, plus NEON `STLUR`, `LDAPUR`, `STL1`, `LDAP1`.
  - `SYSPxt`, `SYSPxt_XZR`, `MRRS`, `MSRR` cover 128-bit system instructions/registers.
  - `HasFP8`, `HasFP8FMA`, `HasFP8DOT2`, `HasFP8DOT4`: FP8 conversions, scaling, FMA, dot product.
  - `HasFAMINMAX`: maps `fmin/fmax(abs(a), abs(b))` forms to `FAMIN`/`FAMAX`.
  - `HasCPA`: checked pointer arithmetic `ADDPT`, `SUBPT`, `MADDPT`, `MSUBPT`.
  - `HasCMPBR`: compare-and-branch register/immediate instructions, aliases, and codegen pseudos.
  - `HasLSFE`: floating-point and BF16 atomic load/store operations.

Dependencies:
- Relies on many symbols defined elsewhere in the AArch64 TableGen hierarchy: register classes (`GPR64`, `FPR128`, `V128`, etc.), subregisters (`dsub`, `ssub`, `sub_32`), predicates (`HasMOPS`, `IsBE`, `HasFP8`, etc.), instruction multiclasses, intrinsic names, custom DAG nodes, and operand classes.
- Explicitly includes at the end:
  - `AArch64InstrAtomics.td`
  - `AArch64SVEInstrInfo.td`
  - `AArch64SMEInstrInfo.td`
  - `AArch64InstrGISel.td`

Integration role:
- This file is central to generating LLVM’s AArch64 instruction selector, assembler/disassembler metadata, aliases, pseudos, and feature-conditional instruction availability.
- The visible chunk bridges high-level LLVM DAG operations and AArch64-specific operations into actual machine instructions or pseudos consumed by later lowering/expansion passes.
- Pseudos such as tail calls, MOPS operations, Swift async context storage, and compare-branch forms are placeholders for later AArch64 backend expansion or emission logic.

Risks:
- Big-endian bitcast patterns are fragile: incorrect `REV`/`EXT` choice can silently reorder lanes and miscompile vector memory traffic.
- Pattern priority matters. Several patterns use `AddedComplexity`; changing complexity can cause less-specific patterns to win.
- Feature predicates are correctness-critical. Missing predicates could expose instructions for unsupported CPUs; overly strict predicates could block legal codegen.
- Pseudo metadata such as `mayLoad`, `mayStore`, `Defs`, `Uses`, `Size`, tied operands, and early-clobber annotations affects scheduling, register allocation, and verifier behavior.
- Some areas explicitly note limitations or FIXME items: nontemporal store lowering is little-endian only, `v1f64` load/store promotion is questioned, and vector-by-element/SVE dot-product patterns are missing.

Study notes:
- Read the big-endian bitcast section together with AArch64 load/store lowering to understand LLVM’s lane-ordering model.
- For a new instruction pattern, check whether an existing multiclass already captures the encoding shape and whether a feature predicate is required.
- For pseudos, study the later expansion pass before changing operands or side-effect flags.
- For scalarized-vector idiom recognition, dot-product and pairwise-add patterns are good examples of matching larger DAG shapes into single target instructions.
