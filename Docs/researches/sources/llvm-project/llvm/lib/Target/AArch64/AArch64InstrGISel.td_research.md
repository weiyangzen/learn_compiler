# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64InstrGISel.td

Source group: `group-006403-f634cd34a11f`
Grouped report: `Docs/researches/groups/group-006403-f634cd34a11f_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64InstrGISel.td`

This file is a TableGen catalog of AArch64 GlobalISel pseudos and importer-visible patterns. It defines target-specific generic instructions under `AArch64GenericInstruction`, then connects them to AArch64 SelectionDAG nodes and concrete instructions with `GINodeEquiv` and `Pat` rules.

Important symbols and configuration:
- `class AArch64GenericInstruction : GenericInstruction` sets `Namespace = "AArch64"` for all pseudos in this file.
- Pseudo instruction families cover:
  - Address formation: `G_ADD_LOW`.
  - Vector rearrangement/shuffle lowering: `G_REV32`, `G_REV64`, `G_UZP1/2`, `G_ZIP1/2`, `G_TRN1/2`, `G_EXT`, `G_DUP`, `G_DUPLANE8/16/32/64`.
  - Vector shifts and conversions: `G_VASHR`, `G_VLSHR`, `G_FPTRUNC_ODD`, `G_SITOF`, `G_UITOF`.
  - FP/vector compares: `G_FCMEQ`, `G_FCMGE`, `G_FCMGT`.
  - Memory hints: `G_AARCH64_PREFETCH`, `G_AARCH64_RANGE_PREFETCH` with `hasSideEffects = 1`.
  - SIMD widening/reduction/dot-product ops: `G_UMULL`, `G_SMULL`, `G_PMULL`, `G_UADDLP`, `G_SADDLP`, `G_UADDLV`, `G_SADDLV`, `G_UDOT`, `G_SDOT`, `G_USDOT`.
  - Immediate/vector bit ops: `G_SQSHLU_I`, `G_SRSHR_I`, `G_URSHR_I`, `G_SLI`, `G_SRI`.
  - `G_BSP`, a generic pseudo later expanded to `BSL/BIT/BIF` after register allocation.
- Many vector pseudos set `GISelMatchGenericTypes = 1`, meaning matching relies on generic operand type consistency at GlobalISel time.
- `GINodeEquiv` entries are the bridge from these pseudos to named AArch64 SD nodes/intrinsics such as `AArch64rev32`, `AArch64pmull`, `AArch64Prefetch`, and `AArch64fcvtxn_n`.

Dependencies visible in the file:
- Core TableGen constructs: `GenericInstruction`, `Pat`, `GINodeEquiv`, `multiclass`, `defm`.
- AArch64-specific register classes and subregisters: `GPR32`, `GPR64`, `V64`, `V128`, `FPR64`, `bsub`, `hsub`, `ssub`, `dsub`.
- Predicate/config hooks: `HasNoLSE`, `GIIgnoreCopies`, `GISelFlags`.
- Addressing-mode abstractions: `am_unscaled64`, `am_indexed16`, `am_indexed32`, `ro16`, `ro32`.
- Intrinsics and target ops referenced directly in patterns: `atomic_cmp_swap_*`, `int_aarch64_stxp/stlxp`, `int_aarch64_neon_*`, `LD1R*`, `ADDP*`, `SMAXP*`, `UMINP*`, `CMP_SWAP_*`.

Integration role:
- This is a translation layer between generic/legalized GlobalISel operations and AArch64-specific machine operations.
- The early part of the file declares pseudos that other GlobalISel phases can emit; the middle `GINodeEquiv` block makes them visible to the SelectionDAG importer; the later `Pat`/`multiclass` sections provide concrete lowering rules for importer-driven matching.
- Several patterns are explicitly importer-oriented, e.g. the comment “only use for GlobalISel via the importer,” and the `PatIgnoreCopies` helper with `GIIgnoreCopies = 1` reduces sensitivity to inserted copies during matching.

Risks and sharp edges visible here:
- Coverage is selective. Lane-store patterns only handle lane `0` and a limited set of vector widths/types, so adjacent cases must be handled elsewhere.
- Atomic compare-swap patterns are gated by `HasNoLSE`; behavior necessarily diverges by subtarget capability.
- Many SIMD reduction patterns rely on `INSERT_SUBREG`/`EXTRACT_SUBREG`/`IMPLICIT_DEF` choreography. Those are compact but easy to misread and sensitive to register-class/subregister correctness.
- Immediate operands vary between typed and untyped forms (`type*`, `untyped_imm_0`), so matcher behavior depends on exact operand modeling.
- Only prefetch pseudos are marked side-effecting here; correctness depends on other memory-affecting operations being represented outside this pseudo set.

Study notes:
- Read this file in three passes: pseudo declarations, `GINodeEquiv` mappings, then `Pat`/`defm` expansions.
- The two multiclasses `SIMDAcrossLanesSignedIntrinsicBHS` and `SIMDAcrossLanesUnsignedIntrinsicBHS` generate most of the NEON across-lane reduction patterns; tracing one instantiation like `defm : ...<"ADDV", int_aarch64_neon_saddv>` clarifies the pattern scheme.
- The vector lane store multiclasses (`VecStoreLane64_0Pat`, `VecStoreULane64_0Pat`, `VecROStoreLane64_0Pat`) are reusable templates for turning `vector_extract(..., 0)` stores into scalar/subregister stores.
- The final `AArch64dup(load ...) -> LD1R*` patterns are straightforward examples of pseudo-to-instruction collapsing after earlier generic vector formation.
