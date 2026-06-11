# Research: sources/llvm-project/llvm/lib/CodeGen/GlobalISel/CombinerHelper.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/lib/CodeGen/GlobalISel/CombinerHelper.cpp`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/CodeGen/GlobalISel/CombinerHelper.cpp/chunk-a753ce4fd08e-00001-of-00002_research.md` |
| 2 | 262144-317987 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/CodeGen/GlobalISel/CombinerHelper.cpp/chunk-a753ce4fd08e-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-a753ce4fd08e-00001-of-00002`

## `sources/llvm-project/llvm/lib/CodeGen/GlobalISel/CombinerHelper.cpp`

Partial view of LLVM GlobalISel’s `CombinerHelper` implementation. This file provides many low-level match/apply helpers used by GlobalISel combiners to rewrite `MachineInstr` generic opcodes into simpler, more legal, or more target-profitable MachineIR forms.

**Purpose and Integration Role**

`CombinerHelper` sits between combiner rules and MachineIR mutation. It owns access to `MachineIRBuilder`, `MachineRegisterInfo`, `GISelChangeObserver`, optional `GISelValueTracking`, optional `MachineDominatorTree`, `LegalizerInfo`, `TargetInstrInfo`, `RegisterBankInfo`, and `TargetRegisterInfo`. Most functions are split into:

- `match...`: recognize a MachineIR pattern and collect match data.
- `apply...`: mutate/replace/erase instructions.
- `try...`: convenience wrapper for match plus apply.

It integrates heavily with GlobalISel legalization and target hooks. Many combines are gated by `isPreLegalize()`, `LegalizerInfo`, `TargetLowering`, memory legality, addressing-mode legality, or register-bank constraints.

**Important Configuration**

- `ForceLegalIndexing`: hidden command-line option forcing indexed load/store legality for testing.
- `PostIndexUseThreshold`: hidden command-line option limiting how many base-pointer uses are scanned for post-indexed addressing combines.
- `DEBUG_TYPE` is `gi-combiner`.

**Core Utility Symbols**

- `CombinerHelper::CombinerHelper(...)`: wires builder, MRI, observer, value tracking, dominator tree, legality info, target info, register-bank info, and register info.
- `getTargetLowering()`, `getMachineFunction()`, `getDataLayout()`, `getContext()`: common accessors.
- `isLegal*()` helpers: central legality predicates for generic opcodes, constants, widening, fewer-elements actions, and pre-legalizer allowance.
- `replaceRegWith`, `replaceRegOpWith`, `replaceOpcodeWith`: observer-aware mutation helpers. These are important because many combines must notify `GISelChangeObserver`.
- `dominates`, `isPredecessor`: local dominance checks, using `MachineDominatorTree` when available and same-block order otherwise.
- `matchEqualDefs`: value-equivalence helper that handles copies, multi-def instructions, invariant loads, physical registers, and `TargetInstrInfo::produceSameValue`.

**Visible Combine Areas**

- Copy and freeze:
  - Removes replaceable `COPY`.
  - Pushes/eliminates `G_FREEZE` only when poison/undef conditions are safe.

- Vector construction/shuffle:
  - Flattens `G_CONCAT_VECTORS` of `G_BUILD_VECTOR` or undef.
  - Converts build-vector of bitcast/unmerge patterns.
  - Converts some shuffles to build-vectors or concat-vectors.
  - Simplifies unmerge/merge, unmerge constants, unmerge undef, dead-lane unmerge to trunc, zext/unmerge patterns.
  - Rebuilds insert-vector-elt chains into `G_BUILD_VECTOR`.
  - Extracts vector elements from build-vectors.
  - Detects full extraction of all build-vector elements and replaces extracts directly.

- Loads/stores and memory:
  - Combines loads followed by extends into extending loads.
  - Folds `load & mask` into `G_ZEXTLOAD`.
  - Folds `G_SEXT_INREG` of loads into `G_SEXTLOAD`.
  - Attempts scalar load from vector load plus extract when simple, legal, fast, and barrier-free.
  - Forms indexed load/store variants with pre/post-index candidates.
  - Combines byte-load OR trees into wider loads, with endian detection and optional `G_BSWAP`.
  - Uses `MachineMemOperand`, `MachinePointerInfo`, volatile/atomic/simple checks, and `TargetLowering::allowsMemoryAccess`.

- Pointer/address arithmetic:
  - Folds chained `G_PTR_ADD` immediates.
  - Reassociates pointer adds while avoiding breaking legal addressing modes.
  - Converts ptr/int round-trips and add of `ptrtoint` into `G_PTR_ADD`.
  - Handles constant `inttoptr` plus pointer offset.
  - Folds null pointer base plus offset into `inttoptr` when address space is integral.

- Integer arithmetic and bitwise:
  - Shift-chain folding, shift-of-shifted-logic, shift-to-unmerge lowering.
  - Mul by power of two to shift.
  - Sub immediate to add negative immediate.
  - Add/sub cancellation patterns.
  - Redundant AND/OR via known bits.
  - URem/SRem/UDiv/SDiv power-of-two and constant divisor lowering using magic multiply sequences.
  - `G_UMULH` by power-of-two to logical shift.
  - Funnel shift recognition, rotate folding, out-of-range rotate modulo.
  - Bitfield extract formation: `G_SBFX`, `G_UBFX` from shifts, masks, and sext-inreg.
  - Saturating truncation recognition from min/max clamps.

- Comparisons/selects/branches:
  - Inverts `G_BRCOND` plus unconditional branch to prefer fallthrough.
  - Folds constant select condition.
  - Pushes NOT through comparison/AND/OR trees using inverse predicates and De Morgan transforms.
  - Simplifies `G_ICMP` using known bits, including true/false replacement.
  - Folds binop into select when select operands and other operand are constants or boolean masks.

- Floating point:
  - Constant-folds unary FP ops including neg, abs, ceil/floor/trunc/round, rint/nearbyint, fpext/fptrunc, sqrt, log2.
  - Folds FP binary ops and FMA when operands are constants.
  - Folds redundant FP neg operands.
  - Converts `fsub -0.0, x` or `+0.0, x` with `nsz` to `fneg(canonicalize x)`.
  - Combines `fadd/fsub` with `fmul` into `G_FMAD` or `G_FMA`, respecting target fusion hooks and fast-math flags.
  - Handles aggressive nested FMA and fpext-fmul forms.
  - Rewrites repeated FP divisions by the same divisor into reciprocal plus multiplies when `FmArcp` and target threshold allow.
  - Handles NaN behavior for `G_FMINNUM/G_FMAXNUM/G_FMINIMUM/G_FMAXIMUM`.

**Dependencies**

Visible includes show dependencies across LLVM ADT, IR constants/patterns, CodeGen MachineIR, GlobalISel helpers, legalization, target lowering, register banks, data layout, APFloat/APInt math, and division-by-constant utilities. Pattern matching relies heavily on `MIPatternMatch`, `GenericMachineInstrs`, `GISelValueTracking`, `LegalizerInfo`, and `TargetLowering`.

**Risks and Correctness Hotspots**

- Observer notifications must surround in-place mutation; missing them can desynchronize combiner/CSE state.
- Many transforms are only valid when legality checks succeed post-legalization.
- Memory combines are sensitive to atomics, volatility, MMO size/type, pointer info, alignment, barriers, and target “fast” memory access answers.
- Dominance fallback without `MDT` is same-block only; cross-block transforms depend on explicit checks.
- Poison/undef and freeze handling is conservative but subtle.
- Register-bank preservation appears in unmerge/merge simplification; post-RegBankSelect combines must avoid invalid banks.
- Address reassociation deliberately avoids breaking legal addressing modes.
- Fast-math/FMA combines depend on flags and target policy; reassociation requires `FmReassoc`.

**Study Notes**

This chunk is best read as a catalog of canonical MachineIR peepholes. The main pattern is: prove legality/profitability, build replacement with `MachineIRBuilder`, then erase or rewrite original instructions with observer-aware helpers. The file is target-sensitive throughout, so combines are not purely algebraic; legality, ABI memory behavior, register banks, and target lowering hooks are part of the semantics. The provided chunk ends mid-function in `matchTruncLshrBuildVectorFold`, so later helpers and file-level closure are not visible here.

### Chunk 2: `chunk-a753ce4fd08e-00002-of-00002`

## `sources/llvm-project/llvm/lib/CodeGen/GlobalISel/CombinerHelper.cpp`

This chunk implements many GlobalISel combine recognizers and builders for simplifying generic machine IR. The visible code is pattern-driven: match functions inspect `MachineInstr`/`Register` graphs using `mi_match`, `MachineRegisterInfo`, known-bits/value-tracking queries, and legality checks, then return a `BuildFnTy` lambda that rewrites the instruction with `MachineIRBuilder`.

Important symbols and transformations include:

- Floating-point select folding:
  - `getFPMinMaxOpcForSelect`, `computeRetValAgainstNaN`, `matchFPSelectToMinMax`, `matchSimplifySelectToMinMax`.
  - Converts `select (fcmp x, y), x, y` shapes into `G_FMINNUM`, `G_FMAXNUM`, `G_FMINIMUM`, or `G_FMAXIMUM`.
  - Carefully distinguishes ordered/unordered predicates, known-NaN behavior, signed-zero behavior, pointer destinations, compare one-use constraints, and target legality.

- Integer compare/select/minmax folding:
  - `matchSelectIMinMax` folds `(icmp X, Y) ? X : Y` into `G_UMIN`, `G_UMAX`, `G_SMIN`, or `G_SMAX`.
  - Requires non-pointer destination, non-equality predicate, one-use compare, matching select operands, and legality or pre-legalizer allowance.

- Select simplifications:
  - `tryFoldSelectOfConstants` rewrites scalar boolean selects over integer constants into `zext`, `sext`, `not`, `add`, `shl`, or `or`.
  - `tryFoldBoolSelectToLogic` rewrites boolean/vector-boolean selects into logical `and`/`or`, using `G_FREEZE` on selected operands where needed to preserve poison/undef behavior.
  - `matchSelect` dispatches these select-specific folds.

- Constant/vector helpers:
  - `isOneOrOneSplat`, `isZeroOrZeroSplat`, `isConstantSplatVector`, `getConstantOrConstantSplatVector`, `isConstantOrConstantVectorI`.
  - Support scalar constants and fixed-vector `G_BUILD_VECTOR` splats. Scalable vectors are explicitly unsupported in these helpers.

- Shift and arithmetic canonicalization:
  - `getMinUselessShift` and `matchShiftsTooBig` detect shifts that discard all meaningful bits and can fold to known results.
  - `matchCommuteConstantToRHS`, `matchCommuteFPConstantToRHS`, and `applyCommuteBinOpOperands` canonicalize constants to RHS, including special operand indices for overflow ops.
  - Several `matchFold...` functions combine add/sub chains with constants, e.g. `(A+C1)-C2 -> A+(C1-C2)`.

- Logical compare folding:
  - `tryFoldAndOrOrICmpsUsingRanges` combines `and`/`or` of two integer comparisons into one comparison using `ConstantRange`, optionally with masks and constant offsets.
  - `tryFoldLogicOfFCmps` combines `and`/`or` of two matching floating-point comparisons by merging predicate bitmasks.
  - `matchAnd` and `matchOr` dispatch these folds.

- Overflow operation folding:
  - `matchAddOverflow` handles `G_UADDO`/`G_SADDO`: dead carry elimination, constant RHS canonicalization, full constant folding, `x + 0`, reassociation with no-wrap adds, and known non-overflow/always-overflow cases using `ConstantRange`.
  - `matchSuboCarryOut` similarly folds signed/unsigned subtract-with-overflow based on known ranges.
  - These rely heavily on legality of `G_ADD`/`G_SUB` and legal constants for carry type.

- Floating-point power expansion:
  - `matchFPowIExpansion` consults target lowering profitability.
  - `applyExpandFPowI` expands integer exponent `powi` into repeated `G_FMUL`, with reciprocal handling for negative exponents and constant `1.0` for exponent zero.

- Vector/shuffle combines:
  - `matchUnmergeValuesAnyExtBuildVector` rewrites `G_UNMERGE_VALUES` of `G_ANYEXT` of `G_BUILD_VECTOR` into scalar any-extends followed by smaller build vectors.
  - `matchShuffleUndefRHS` turns RHS shuffle references into undef mask lanes.
  - `matchShuffleDisjointMask` replaces an unused shuffle source with `G_IMPLICIT_DEF`, commuting mask indices if only source 2 is used.
  - `commuteMask` updates shuffle indices between source halves.

- Miscellaneous:
  - `matchRedundantBinOpInEquality` simplifies comparisons like `(X + Y) == X` or `(X ^ Y) != X` into comparisons against zero.
  - `matchSimplifyNegMinMax` changes negated min/max forms into inverse min/max opcodes.
  - `matchCtls` recognizes idioms around `ctlz`, sign masks, and optional bit forcing to build `G_CTLS`.
  - `matchAVG` validates legality and operand type compatibility for average idioms.

Key dependencies visible in this chunk include `MachineIRBuilder`, `MachineRegisterInfo`, `LLT`, `TargetOpcode`, `GSelect`, `GICmp`, `GFCmp`, `GAdd`, `GSub`, `GShuffleVector`, `ConstantRange`, `APInt`, `KnownBits`, `CmpInst`, `ICmpInst`, `FCmpInst`, target legality interfaces such as `isLegal`, `isLegalOrBeforeLegalizer`, `isConstantLegalOrBeforeLegalizer`, and value-tracking through `VT`.

The integration role is as a reusable combine helper layer for GlobalISel. Each matcher recognizes a local machine-IR idiom, validates semantic safety and target legality, and records a builder lambda. Application helpers then build replacement generic instructions and erase or replace the old instruction. The code is sensitive to legalization phase behavior: many folds are guarded by “legal or before legalizer” checks so they can run both before and after target legalization constraints are fully enforced.

Main risks are semantic edge cases: NaN handling, signed zero, poison/undef propagation, one-use assumptions, vector lane semantics, scalable-vector exclusions, pointer types, overflow flags, and legality mismatches between old and replacement opcodes. The FP min/max select fold is especially subtle because `fminnum/fmaxnum` and `fminimum/fmaximum` differ around NaNs and signed zero. Range-based compare folding is also high-risk because it synthesizes masks, offsets, constants, and predicates from `ConstantRange` reasoning.

Study notes: read these functions as small proof obligations. For each combine, identify the matched IR shape, the semantic preconditions, legality checks, and the exact replacement emitted by `MatchInfo`. Pay particular attention to uses of `MRI.hasOneNonDBGUse`, `m_OneUse`, and `m_OneNonDBGUse`; they often justify deleting or folding producer instructions. Also track when constants are obtained “with look-through,” since COPYs and fold barriers affect canonicalization behavior.
