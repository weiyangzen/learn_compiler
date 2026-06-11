# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/SILateBranchLowering.cpp

Source group: `group-006458-fc89be67e197`
Grouped report: `Docs/researches/groups/group-006458-fc89be67e197_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SILateBranchLowering.cpp`

Purpose: late machine pass that performs final branch-oriented cleanup/lowering, specifically early-terminate lowering, chain-call pseudo expansion, and placement normalization for `SI_RETURN_TO_EPILOG`.

Important symbols/configuration:
- `SILateBranchLowering` holds `GCNSubtarget`, `SIInstrInfo`, `SIRegisterInfo`, `MachineDominatorTree`, `MachineLoopInfo`, and `AMDGPU::LaneMaskConstants`.
- Main helpers:
  - `generateEndPgm`: emits required PS null export if needed, then `S_ENDPGM`.
  - `splitBlock`: splits a `MachineBasicBlock` at an inserted branch and updates dominator tree and optional loop info.
  - `copyOpWithoutRegFlags`: copies operands while stripping register flags like kill/dead.
  - `expandChainCall`: lowers `SI_CS_CHAIN_TC_*` pseudos into EXEC setup plus final `SI_TCRETURN_CHAIN`; dynamic-VGPR form also emits `S_ALLOC_VGPR` and `S_CSELECT_B64`/lane-mask select.
  - `earlyTerm`: converts `SI_EARLY_TERMINATE_SCC0` into `S_CBRANCH_SCC0` to a shared early-exit block.
- Pass plumbing exists in both legacy and new PM forms; preserved analyses are `MachineDominatorTree` and `MachineLoopInfo`.

Dependencies:
- Includes AMDGPU target headers plus machine CFG analyses: `MachineDominators`, `MachineLoopInfo`, `SIMachineFunctionInfo`.
- Uses AMDGPU target metadata queries from the function/subtarget: calling convention, color/depth export requirements, gfx generation, null-export target capability.
- Depends on pseudos and named operands defined elsewhere in the AMDGPU backend, especially the `SI_CS_CHAIN_TC_*`, `SI_EARLY_TERMINATE_SCC0`, and `SI_RETURN_TO_EPILOG` opcodes.

Integration role:
- This is the concrete late-lowering implementation for pseudos introduced earlier in instruction selection/TableGen.
- It finalizes branch structure close to emission time: removes useless fallthrough `S_BRANCH` at `-O0`, materializes a shared early-exit epilog block, normalizes return-to-epilog placement, and converts chain-call pseudos into hardware-visible control-flow instructions.
- The pass is careful to keep machine CFG analyses valid by explicitly mutating dominator and loop info during splits and edge insertions.

Risks:
- CFG correctness depends on the manual analysis maintenance in `splitBlock`, `earlyTerm`, and epilog rewrites. Missing an update would corrupt later passes.
- `expandChainCall` intentionally strips reg flags when operands are reused across multiple new instructions; incorrect handling here would create bad kill semantics and post-RA hazards.
- `generateEndPgm` encodes shader-stage and export assumptions. Pixel-shader exit behavior changes with gfx generation and export flags; mistakes would break shader termination semantics.
- Early termination is explicitly skipped for GS. That special case is easy to overlook when modifying the pass.

Study notes:
- Pair this file with the pseudos in `SIInstructions.td`: `SI_EARLY_TERMINATE_SCC0`, `SI_RETURN_TO_EPILOG`, `SI_CS_CHAIN_TC_W32/W64(_DVGPR)`, and `SI_TCRETURN_CHAIN`.
- The control-flow transformations are modest but very targeted: one shared early-exit block, one shared empty end block for epilog returns, and in-place pseudo expansion for chain calls.
- `LaneMaskConstants` is the key abstraction for wave32/wave64-sensitive EXEC manipulation; it supplies the right EXEC register, move opcode, and cselect opcode without hardcoding width-specific forms.
