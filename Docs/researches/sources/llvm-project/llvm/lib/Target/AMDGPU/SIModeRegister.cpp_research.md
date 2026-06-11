# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/SIModeRegister.cpp

Source group: `group-006460-2d43fd62cb00`
Grouped report: `Docs/researches/groups/group-006460-2d43fd62cb00_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIModeRegister.cpp`
- Purpose: machine-function pass that inserts `S_SETREG_*` instructions to ensure instructions see the required AMDGPU MODE register state, currently focused on floating-point rounding mode handling.
- Important symbols:
  - `Status`: compact mask/value lattice for known MODE bits. Supports `merge`, `mergeUnknown`, `intersect`, `delta`, compatibility, and combinability checks.
  - `BlockData`: per-basic-block analysis record storing required entry mode, net change, exit mode, predecessor intersection, first insertion point, and whether exit has been established.
  - `SIModeRegister`: pass implementation split into three phases.
- Dependencies/config:
  - Uses `SIInstrInfo` to detect instructions that use FP DP rounding or need pseudo lowering.
  - Consumes AMDGPU opcodes and hardware-register encodings (`AMDGPU::Hwreg::ID_MODE`).
  - Skips the pass entirely for `strictfp` functions, because constrained FP intrinsics already encode non-default semantics.
- Integration role:
  - Phase 1 scans blocks, rewrites certain pseudo ops into concrete instructions, computes per-block requirements/change, and inserts intra-block `setreg`s where possible.
  - Phase 2 propagates predecessor exit-state intersections through CFG with a worklist.
  - Phase 3 inserts block-entry `setreg`s if predecessor-provided state does not satisfy the block’s deferred entry requirement.
- Risks / sharp edges:
  - Explicit existing `S_SETREG_*` instructions are treated conservatively as authoritative; non-immediate writes make affected MODE bits unknown, which can reduce optimization.
  - `Status::intersect` / `delta` logic is compact and nontrivial; any misunderstanding here would miscompile mode-sensitive FP ops.
  - Pseudos such as `FPTRUNC_ROUND_*` are mutated in place by removing operands and changing descriptors during analysis, so pass ordering matters.
- Study notes:
  - The key mental model is dataflow over partially-known MODE bits, not a simple boolean “mode on/off”.
  - The three-phase structure exists to avoid inserting redundant `setreg`s before entry requirements are known from all predecessors.
