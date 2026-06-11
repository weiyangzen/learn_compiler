# Research: sources/llvm-project/llvm/include/llvm/CodeGen/TailDuplication.h

Source group: `group-006180-d8188db5afd5`
Grouped report: `Docs/researches/groups/group-006180-d8188db5afd5_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/TailDuplication.h`
- Purpose: pass-manager wrappers for machine tail duplication.
- Important symbols: templated `TailDuplicatePassBase<DerivedT, PreRegAlloc>`, `EarlyTailDuplicatePass`, `TailDuplicatePass`, and explicit template instantiations.
- Dependencies: `MBFIWrapper`, `MachineFunction`, and machine pass manager.
- Integration role: exposes two variants, one pre-regalloc (`EarlyTailDuplicatePass`, clears `NoPHIs`) and one post-regalloc/general pass, both delegating actual logic to shared implementation.
- Risk: pass flavor matters because CFG edits before RA must maintain SSA/PHI correctness differently from later phases.
