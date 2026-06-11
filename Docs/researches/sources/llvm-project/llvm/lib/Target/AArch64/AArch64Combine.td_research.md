# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64Combine.td

Source group: `group-006399-49380b6a6859`
Grouped report: `Docs/researches/groups/group-006399-49380b6a6859_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64Combine.td`

Purpose: TableGen specification of AArch64 GlobalISel combine rules and combiner groupings across pre-legalizer and post-legalizer phases.

Important symbols/configuration:
- Individual `GICombineRule`s cover AArch64-specific patterns such as `icmp_redundant_trunc`, `fold_global_offset`, `ext_addv_to_udot_addv`, `mul_const`, `extmultomull`, `subaddmulreassoc`, `combine_mul_cmlt`.
- `GIDefMatchData` records typed match payloads, including tuples, pairs, and function callbacks.
- Reusable classes/groupings: `push_opcode_through_ext`, `unmerge_duplane`, `extract_duplane`, `shuffle_vector_lowering`, `icmp_lowering`, `build_vector_lowering`.
- Top-level combiners: `AArch64PreLegalizerCombiner`, `AArch64O0PreLegalizerCombiner`, `AArch64PostLegalizerLowering`, `AArch64PostLegalizerCombiner`.
- Feature gating appears via `let Predicates = [HasDotProd]`.

Dependencies/integration:
- Includes generic `llvm/Target/GlobalISel/Combine.td`; apply/match bodies call out to C++ helpers such as `matchREV`, `applyFoldGlobalOffset`, `matchExtMulToMULL`.
- Encodes which combine sets run at `-O0` vs optimized modes and before vs after legalization.

Risks:
- This file is declarative glue; correctness depends on external C++ matcher/apply helpers not shown here.
- Ordering inside combiner lists matters for profitability and canonicalization, but rationale is mostly implicit in list order.
- Several rules are marked `wip_match_opcode`, suggesting opcode-only entry filtering before deeper matching.

Study notes:
- Useful to study as the dispatch map for AArch64 GISel combines: what patterns exist, when they run, and what match-data types flow into helper code.
- Vector shuffle lowering is a major theme: `rev`, `zip`, `uzp`, `dup`, `trn`, `ext`, `fullrev`, `shuf_to_ins`, `form_duplane`.
