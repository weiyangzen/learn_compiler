# Research: sources/llvm-project/llvm/include/llvm/CodeGen/MachineVerifier.h

Source group: `group-006177-07a027578930`
Grouped report: `Docs/researches/groups/group-006177-07a027578930_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineVerifier.h`
- Purpose: declares the new-PM machine verifier pass.
- Important symbols: `MachineVerifierPass`, optional `Banner` string, `run`.
- Dependencies: `MachinePassManager.h`, string support.
- Integration role: validation pass for machine IR correctness during/after backend transformations.
- Risks: banner is purely diagnostic context; correctness guarantees depend entirely on implementation.
- Study notes: minimal wrapper header; pair with legacy creator declarations in `Passes.h`.
