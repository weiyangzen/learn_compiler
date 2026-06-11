# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/SIInsertHardClauses.cpp

Source group: `group-006456-ae35b0ac8c39`
Grouped report: `Docs/researches/groups/group-006456-ae35b0ac8c39_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIInsertHardClauses.cpp`
Implements the AMDGPU machine pass that inserts explicit `s_clause` instructions on GPUs with hard-clause support. The pass does not schedule memory ops itself; it recognizes already-clustered runs of compatible instructions and marks them as clauses for hardware cache/coherency benefits.

Important symbols and configuration:
- Hidden CLI option `amdgpu-hard-clause-length-limit` caps per-clause length; function attribute `"amdgpu-hard-clause-length-limit"` is also honored.
- `enum HardClauseType` classifies instructions by hardware clause category, with different taxonomies for GFX10/GFX1250 vs GFX11+, plus internal/ignore/illegal sentinels.
- `SIInsertHardClauses::getHardClauseType` is the core classifier. It uses `SIInstrInfo` predicates, subtarget generation checks, and `AMDGPU::MIMGInfo` / `MIMGBaseOpcodeInfo` to distinguish VMEM/FLAT/MIMG/BVH/SMEM cases.
- `ClauseInfo` tracks the current candidate clause: `Type`, `First`, `Last`, `Length`, trailing internal instructions, and base operands for clustering checks.
- `emitClause` materializes `AMDGPU::S_CLAUSE` and uses `finalizeBundle` to bundle the clause range.

Dependencies and integration role:
- Depends on `GCNSubtarget`, `SIInstrInfo`, `TargetRegisterInfo`, memory operand introspection (`getMemOperandsWithOffsetWidth`), and clustering policy via `shouldClusterMemOps`.
- Runs as both legacy and new PM machine pass (`SIInsertHardClausesLegacy`, `SIInsertHardClausesPass`), preserving CFG.
- Sits after scheduling/register allocation logic that already grouped similar memory instructions; this pass only annotates those groups.

Risks:
- If base operands cannot be recovered, the pass silently degrades by treating the instruction as unclausable.
- Existing explicit `S_CLAUSE` instructions are respected to avoid nested clauses; this means earlier passes can constrain later clause formation.
- The pass intentionally allows `S_NOP` inside a clause but treats most other non-memory instructions as illegal boundaries; mistakes in classification would change hardware-visible bundling.
- Hard-clause legality differs by generation, especially for GFX10 NSA image instructions (`hasNSAClauseBug`), so subtarget checks are critical.

Study notes:
- The key control flow is: classify instruction, optionally gather base operands, decide whether to extend or flush current clause, then emit at block end.
- The distinction between “hard clauses” here and restartable/XNACK groups is explicit in the file comment and matters for understanding why some internal instructions are tolerated.
- Good entry points for deeper study are `getHardClauseType`, the `shouldClusterMemOps` gate, and `emitClause`.
