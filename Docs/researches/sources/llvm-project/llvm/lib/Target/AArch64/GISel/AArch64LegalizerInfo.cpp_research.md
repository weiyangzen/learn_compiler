# Research: sources/llvm-project/llvm/lib/Target/AArch64/GISel/AArch64LegalizerInfo.cpp

Source group: `group-006424-2334740c3d86`
Grouped report: `Docs/researches/groups/group-006424-2334740c3d86_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/GISel/AArch64LegalizerInfo.cpp`

Purpose: defines AArch64 GlobalISel legalization policy and custom legalization/lowering hooks. The constructor builds the legality table for generic opcodes based on `LLT` shapes, subtarget features, and code model; the rest of the file implements custom legalization for cases that need target-specific MIR rewrites.

Important symbols/configuration:
- `AArch64LegalizerInfo::AArch64LegalizerInfo(const AArch64Subtarget &ST)`: central legality table builder.
- Early feature gate: if `!ST.hasNEON() || !ST.hasFPARMv8()`, it computes empty legacy tables and returns.
- Feature flags materially change legality: `HasFP16`, `HasCSSC`, `HasRCPC3`, `HasSVE`, `ST.hasMOPS()`, `ST.outlineAtomics()`, `ST.hasLSE()`, `TM.getCodeModel() == CodeModel::Small`.
- Extensive `getActionDefinitionsBuilder(...)` chains define `legalFor`, `customFor/customIf`, `lower`, `libcallFor`, scalar/vector widening, clamping, scalarization, bitcasts, etc.
- Custom handlers wired through `legalizeCustom(...)`: `legalizeVaArg`, `legalizeLoadStore`, `legalizeShlAshrLshr`, `legalizeSmallCMGlobalValue`, `legalizeBitfieldExtract`, `legalizeFunnelShift`, `legalizeRotate`, `legalizeCTPOP`, `legalizeAtomicCmpxchg128`, `legalizeCTTZ`, `legalizeMemOps`, `legalizeExtractVectorElt`, `legalizeDynStackAlloc`, `legalizePrefetch`, `legalizeBitcast`, `legalizeConcatVectors`, `legalizeFptrunc`.
- `legalizeIntrinsic(...)` lowers a large set of AArch64 and generic intrinsics to target pseudos or generic MIR.

Dependencies:
- Core GlobalISel APIs: `LegalizerInfo`, `LegalizerHelper`, `MachineIRBuilder`, `MachineRegisterInfo`, `MIPatternMatch`.
- AArch64 target data from `AArch64Subtarget`, target opcodes/pseudos, relocation flags (`AArch64II::*`), register classes.
- IR intrinsic IDs from `Intrinsics.h` / `IntrinsicsAArch64.h`.

Integration role:
- This is the AArch64 legality contract between generic MIR generation and later combining/selection.
- Pre/post-legalizer combiners and lowering passes depend on these legality choices; many custom rewrites are clearly designed to preserve selector-imported pattern matches.
- The file also bridges generic opcodes to AArch64-specific pseudos before instruction selection, especially for atomics, prefetch, memops, vector ops, and code-model-sensitive globals.

Risks:
- Very high feature-interaction surface: NEON/FP16/SVE/MOPS/LSE/RCPC3/code model all change behavior.
- Memory/atomic rewrites are correctness-sensitive: 128-bit load/store lowering, `cmpxchg` expansion, ordering checks, outline-vs-inline atomics.
- Some legality relies on later passes/selectors recognizing specific widened/bitcasted forms; changing one table rule can silently break imported patterns.
- Several TODO/FIXME comments indicate known incompleteness around generated tables, SVE pointer vectors, bitcasts, and suboptimal codegen.

Study notes:
- Read top-down in three passes: constructor legality tables, `legalizeCustom`, then `legalizeIntrinsic`.
- Focus first on recurring legalization idioms: widen/clamp/scalarize/custom/libcall.
- Useful hotspots: global address lowering (`legalizeSmallCMGlobalValue`), 128-bit atomics/load-store, `CTPOP` custom lowering, and `FPTRUNC` handling for `f64 -> {f16,bf16}`.
