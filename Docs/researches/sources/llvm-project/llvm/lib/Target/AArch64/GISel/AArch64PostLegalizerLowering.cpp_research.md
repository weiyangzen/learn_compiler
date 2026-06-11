# Research: sources/llvm-project/llvm/lib/Target/AArch64/GISel/AArch64PostLegalizerLowering.cpp

Source group: `group-006424-2334740c3d86`
Grouped report: `Docs/researches/groups/group-006424-2334740c3d86_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/GISel/AArch64PostLegalizerLowering.cpp`

Purpose: post-legalization lowering pass that rewrites legal generic MIR into AArch64-specific pseudos or more selector-friendly forms. This offloads pattern recognition from instruction selection.

Important symbols/configuration:
- `ShuffleVectorPseudo` struct models target shuffle pseudos before emission.
- Extensive shuffle matching helpers:
  - `matchREV`, `matchTRN`, `matchUZP`, `matchZip`, `matchDup`, `matchEXT`, `matchINS`
  - apply helpers emit `G_REV*`, `G_TRN*`, `G_UZP*`, `G_ZIP*`, `G_DUP*`, `G_EXT`, insert/extract-based forms.
- Other lowering helpers:
  - non-constant `G_INSERT_VECTOR_ELT` lowered through stack store/load
  - vector shift-by-immediate lowered to `AArch64::G_VASHR` / `G_VLSHR`
  - `G_ICMP` immediate/predicate adjustment for arithmetic-immediate selection
  - vector `G_FCMP` lowered to AArch64 compare pseudos
  - non-constant `G_BUILD_VECTOR` lowered to insert chains
  - truncstore formation
  - vector `G_SEXT_INREG` lowered back through `LegalizerHelper`
  - `G_UNMERGE_VALUES` / `G_EXT` cleanup
  - `v2s64` multiply scalarization trigger
- Pass wrapper: `runPostLegalizerLowering(...)` with `EnableFullDCE=false`, `MaxIterations=1`.

Dependencies:
- AArch64 shuffle/imm utilities: `AArch64PerfectShuffle`, `AArch64ExpandImm`, `AArch64GlobalISelUtils`.
- `AArch64LegalizerInfo` is included, indicating tight coupling with earlier legality choices.
- Core combiner and MIR builder APIs.

Integration role:
- This is the “selector preparation” pass after legality is fixed but before actual opcode selection.
- It converts generic operations into target pseudos that the importer/selector knows how to match, especially vector shuffle/compare/addressing patterns.

Risks:
- Many transforms encode target selection knowledge directly; if selector patterns or pseudo semantics change, this pass can become stale.
- Stack-based lowering for non-constant vector insert is correctness-sensitive and may be expensive; it is clearly a fallback path.
- Immediate adjustment logic for `G_ICMP` tries to trade predicate changes against better materialization cost; subtle signed/unsigned edge cases matter.

Study notes:
- Best studied by category: shuffle lowering first, then compare/immediate lowering, then fallback structural rewrites.
- This file explains many “why is generic MIR turned into this odd pseudo?” questions in the AArch64 pipeline.
