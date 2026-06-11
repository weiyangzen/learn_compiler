# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/SIInstructions.td

Source group: `group-006458-fc89be67e197`
Grouped report: `Docs/researches/groups/group-006458-fc89be67e197_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIInstructions.td`

Purpose: central TableGen description file for AMDGPU SI/GCN instruction selection glue. In this excerpt it does three jobs: pulls in core opcode families (`SOPInstructions.td`, `VOPInstructions.td`, `SMInstructions.td`, `FLATInstructions.td`, `BUFInstructions.td`, `EXPInstructions.td`, `DSDIRInstructions.td`, `VINTERPInstructions.td`), defines many SI-specific pseudos and generic opcodes, and encodes a very large body of SelectionDAG/GlobalISel patterns that map LLVM IR/intrinsics/legalized DAG shapes onto AMDGPU machine instructions.

Important symbols/configuration:
- `GCNPat`, `UniformSextInreg`, `DivergentSextInreg`: reusable pattern wrappers that steer matching based on divergence.
- VINTRP block: `V_INTERP_P1_F32`, `V_INTERP_P2_F32`, `V_INTERP_MOV_F32` with subtarget gates like `has32BankLDS`, `has16BankLDS`, `isNotGFX90APlus`.
- Pseudos for late/custom lowering: traps (`ENDPGM_TRAP`, `SIMULATED_TRAP`), fences (`ATOMIC_FENCE`), whole-wave/WQM control (`WQM`, `SOFT_WQM`, `STRICT_WWM`, `ENTER_STRICT_WWM`, `SI_INIT_WHOLE_WAVE`, `SI_WHOLE_WAVE_FUNC_RETURN`), chain/tail calls (`SI_TCRETURN*`, `SI_CS_CHAIN_TC_*`), CFG structurizer ops (`SI_IF`, `SI_ELSE`, `SI_LOOP`, `SI_END_CF`), spill/restore families, indirect register access pseudos, and `SI_EARLY_TERMINATE_SCC0`.
- Pattern-control predicates are pervasive: `WaveSizePredicate`, `True16Predicate`, `SubtargetPredicate`, `OtherPredicates`, `GISelShouldIgnore`, `AddedComplexity`. These are the main configuration knobs deciding instruction forms across wave32/wave64, true16/fake16/no-true16, and gfx generation boundaries.
- Generic GlobalISel opcodes near the end (`G_AMDGPU_*`, `G_SI_CALL`) model AMDGPU-specific generic operations before final selection.

Dependencies:
- Depends heavily on register classes/types/macros defined elsewhere: `VGPR_32`, `SReg_64`, `VReg_64`, `VOP3Mods`, `DivergentBinFrag`, `UniformBinFrag`, `Extract_Element`, `BitConvert`, etc.
- Relies on many AMDGPU intrinsics and pseudo SDNodes visible in patterns: `int_amdgcn_*`, `AMDGPU*`, `fptrunc_round`, `readcyclecounter`, `callseq_start/end`, `sponentry`, `fcanonicalize`, `bswap`, `fcopysign`, `fshr`, `ptradd`.
- Integration with later passes is explicit via `usesCustomInserter`, `isMeta`, `isAsmParserOnly`, and comments naming consumers like WQM pass, ModeRegister pass, CFG structurizer, SIFoldOperands, regalloc/spill lowering.

Integration role:
- This file is the declarative contract between LLVM IR/legalized DAG/GlobalISel generic ops and concrete AMDGPU ISA or pseudo-ISA.
- Many definitions intentionally defer lowering to later C++ passes: custom inserters expand complex pseudos, branch/control-flow pseudos survive until CFG/late branch lowering, spill pseudos survive until frame lowering, and generic `G_AMDGPU_*` ops preserve AMDGPU semantics through GISel.
- The file also encodes codegen policy, not just legality: e.g. preferring `mac` over `mad`, choosing SALU vs VALU by divergence, selecting true16/fake16 forms, and using `AddedComplexity` to bias pattern choice.

Risks:
- Pattern precedence is fragile: many comments reference workaround behavior (`AddedComplexity`, `GISelShouldIgnore`, duplicate patterns, phase-ordering workarounds, “FIXME” notes). Small edits can silently change selected encodings.
- Subtarget/predicate combinatorics are high. Features like wave size, gfx generation, denorm modes, true16 mode, and packed-instruction support interact throughout; regressions can be architecture-specific.
- Numerous pseudos require exact late expansion semantics (`usesCustomInserter`, terminator wrappers, whole-wave returns, chain calls). Misalignment with lowering passes can produce invalid CFG, wrong EXEC handling, or bad liveness.
- Spill/indirect-addressing pseudos touch `M0`, `EXEC`, `SCC`, `VCC`, AGPR/VGPR differences, and size accounting; those are sensitive to register allocation and ABI details.

Study notes:
- Read this file by subsystem, not linearly: VINTRP, pseudo/control-flow, spill/indirect addressing, type-conversion/canonicalization patterns, then GenericISel opcodes.
- Track how divergence splits scalar vs vector lowering: `Uniform*` patterns usually target SALU/SGPR forms, `Divergent*` patterns target VALU/VGPR forms.
- The most important late-lowering hooks in this excerpt are `SI_EARLY_TERMINATE_SCC0`, `SI_RETURN_TO_EPILOG`, `SI_CS_CHAIN_TC_*`, whole-wave pseudos, and spill/indirect-access pseudos; these are where TableGen intent crosses into C++ implementation.
