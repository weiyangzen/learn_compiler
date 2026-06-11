# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64SMEInstrInfo.td

Source group: `group-006409-819591b87356`
Grouped report: `Docs/researches/groups/group-006409-819591b87356_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64SMEInstrInfo.td`
Purpose: TableGen source for AArch64 SME/SME2/SME2.x instruction selection and pseudo-instruction definitions. It defines SelectionDAG nodes, pseudo ops, pattern matches, feature gating predicates, and large macro-instantiated instruction families for matrix/tile, ZA/ZT state, loads/stores, conversions, and outer/dot/multiply-accumulate operations.

Important symbols/configuration:
- Custom ISD nodes for streaming mode and ZA/ZT ABI plumbing: `AArch64_smstart`, `AArch64_smstop`, `AArch64_cond_smstart`, `AArch64_cond_smstop`, `AArch64_restore_zt`, `AArch64_save_zt`, `AArch64EntryPStateSM`, `AArch64_check_matching_vl`, `AArch64_inout_za_use`, `AArch64_requires_za_save`, `AArch64_requires_zt0_save`, `AArch64_sme_state_alloc`, `AArch64CoalescerBarrier`.
- Pseudos with custom insertion/post-isel behavior: `EntryPStateSM`, `CHECK_MATCHING_VL_PSEUDO`, `RestoreZAPseudo`, `MSRpstatePseudo`, `CommitZASavePseudo`, `COALESCER_BARRIER` family.
- Feature predicates drive availability and encoding selection: `HasSME`, `HasSME2`, `HasSME2p1/p2/p3`, `HasSMEI16I64`, `HasSMEF64F64`, `HasSMEF16F16`, `HasSMEF8F16`, `HasSMEF8F32`, `HasSMEB16B16`, `HasSME_MOP4`, `HasSME_TMOP`, `HasSVEB16B16`, `HasSVEBFSCALE`, `HasFP8`, `HasFAMINMAX`, `HasSME_LUTv2`, `HasSMEandIsNonStreamingSafe`, `HasSME2andIsNonStreamingSafe`.
- Special lowering patterns include `RDSVLI_XI`/`AArch64rdsvl` handling, `MRS/MSR` mapping for `TPIDR2_EL0`, unconditional and conditional `smstart/smstop`, and coalescer barriers across `FPR16/32/64/128`.

Dependencies/integration role:
- Depends heavily on TableGen multiclasses/macros defined elsewhere (`sme_*`, `sme2_*`, `sve_*`) plus AArch64 intrinsics such as `int_aarch64_sme_*` and DAG helpers like `SDNodeXForm("trunc_imm")`.
- Sits at the boundary between LLVM IR/intrinsics and generated AArch64 instruction selector/MC descriptions. ABI-related pseudos here feed later custom inserters/post-isel hooks rather than mapping directly to single hardware instructions.
- Encodes architectural side effects via `Uses = [VG]`, `Defs = [VG]`, `[FPCR]`, `[FPMR, FPCR]`, `SDNPHasChain`, `SDNPMayLoad`, and `SDNPMayStore`, which is critical for correct scheduling/state tracking.

Risks:
- This file is macro-dense and feature-fragmented; small predicate or opcode mistakes can silently mis-gate instructions or bind the wrong intrinsic/encoding.
- Reused mnemonic families (`FMOPA`, `FMOP4A`, `BFMUL`, etc.) appear under multiple feature sets with different element widths/semantics, so audits need to distinguish widening vs non-widening and ZA16/ZA32/ZA64 targets carefully.
- ABI/state pseudos are correctness-sensitive because they intentionally defer expansion; mismatches with custom inserters or post-isel hooks would not be visible from this file alone.

Study notes:
- Read top-down in layers: state-management pseudos and ABI nodes first, classic SME ops next, then SME2/2.1/2.2/2.3 feature blocks.
- The repeated naming scheme is meaningful: `M` = ZA/tile, `Z` = vector, `T` = `ZT0`, `P` = predicate, `VG2/VG4` = grouped vector forms, suffixes like `BtoS`/`HtoD` indicate element widening/conversion direction.
- For any individual instruction family, the key facts are usually: predicate gate, macro class used, element/register shape operands, intrinsic symbol, and extra system register dependencies.
