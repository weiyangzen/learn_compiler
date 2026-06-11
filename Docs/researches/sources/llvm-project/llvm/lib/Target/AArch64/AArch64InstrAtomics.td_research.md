# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64InstrAtomics.td

Source group: `group-006402-83241d8fe70e`
Grouped report: `Docs/researches/groups/group-006402-83241d8fe70e_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64InstrAtomics.td`

- Purpose: TableGen pattern file mapping LLVM atomic DAG/intrinsic forms onto AArch64 atomic instructions, exclusive LL/SC primitives, and feature-gated LSE/RCPC/LSFE instruction families.
- Important symbols/configuration:
  - Fence lowering:
    - generic `atomic_fence` -> `MEMBARRIER`
    - stronger/order-specific fences -> `DMB` with immediate domains (`0x9`, `0xb`)
  - PatFrag wrappers encode ordering semantics:
    - `relaxed_load`, `acquiring_load`, `seq_cst_load`
    - `releasing_store`, `relaxed_store`
  - Feature predicates steer opcode selection:
    - `HasRCPC`, `HasRCPC3`, `HasRCPC_IMMO`, `UseLDAPUR`
    - `HasLSE`, `HasLSFE`, `HasNEON`
- Dependencies:
  - Relies on predeclared addressing-mode fragments such as `am_indexed*`, `am_unscaled*`, `ro_Windexed*`, `ro_Xindexed*`.
  - Uses AArch64 instruction defs like `LDAR*`, `STLR*`, `LDXR*`, `STXR*`, `LDAP*`, `STLUR*`, plus multiclasses/macros such as `LDOPregister_patterns`, `CASregister_patterns`, `LDFPOPregister_patterns`.
  - LL/SC intrinsics depend on `int_aarch64_ldxr`, `ldaxr`, `stxr`, `stlxr`, `clrex`.
- Integration role:
  - This is the selector-layer mapping from atomic IR semantics to actual machine opcodes for both SelectionDAG and GlobalISel.
  - It encodes the distinction between “truly atomic with ordering” vs “relaxed enough to use ordinary load/store addressing modes”.
  - The `CMP_SWAP_*` pseudos provide an alternate post-regalloc `-O0` cmpxchg path to avoid spills breaking the exclusive monitor between `LDXR` and `STXR`.
- Atomic load/store behavior visible here:
  - Acquire/seq_cst loads use `LDAR*` or RCpc `LDAPR*`/`LDAPUR*` when predicates allow.
  - Release stores use `STLR*` or `STLUR*` for unscaled RCpc-immediate forms.
  - Relaxed atomics reuse normal load/store addressing richness, including indexed and unscaled forms.
  - FP atomic loads/stores are represented via integer atomics plus `bitconvert`, selecting FP register load/store opcodes.
- Exclusive-operation coverage:
  - `ldxr_*`/`ldaxr_*` PatFrags dispatch by memory width with `GISelPredicateCode` mirroring byte size.
  - Narrow results are materialized with `SUBREG_TO_REG`; narrow stores use `EXTRACT_SUBREG` or recognize masked/zext forms.
  - `CLREX` is exposed directly via `int_aarch64_clrex`.
- Feature-extension coverage:
  - `HasLSE`: register-form atomic RMW, swap, cmpxchg families, including GISel-only sub/and fixups (`atomic_load_sub`, `atomic_load_and`).
  - `HasLSFE`: floating-point atomic RMW families (`LDFADD`, `LDFMAX`, `LDBFADD`, etc.).
  - `HasRCPC3` + `HasNEON`: lane-form `LDAP1`/`STL1` patterns for vector lane atomic access.
- Risks:
  - Correctness is highly sensitive to memory ordering and predicate guards; the same IR shape can intentionally map to very different instructions depending on subtarget features.
  - Narrow-width exclusive patterns depend on subregister and masking canonical forms; missed combines can reduce match quality.
  - The `-O0` cmpxchg workaround indicates a real backend hazard: register allocation/spills can invalidate LL/SC sequences.
  - Comments note some patterns exist only for GlobalISel because SelectionDAG canonicalizes certain ops first; debugging mismatches requires knowing which pipeline produced the MIR.
- Study notes:
  - Best reading order is fence patterns, ordinary atomic loads/stores, LL/SC intrinsics, `-O0` cmpxchg pseudos, then feature-gated LSE/LSFE/RCPC sections.
  - The PatFrag property bits (`IsAtomic`, `IsAtomicOrdering*`) are the key to understanding why normal-looking load/store patterns still encode atomic semantics.
