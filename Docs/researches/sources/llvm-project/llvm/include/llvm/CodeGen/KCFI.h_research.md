# Research: sources/llvm-project/llvm/include/llvm/CodeGen/KCFI.h

Source group: `group-006173-d60274f726e3`
Grouped report: `Docs/researches/groups/group-006173-d60274f726e3_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/KCFI.h`
- Purpose: declares a required machine pass implementing kernel control-flow integrity.
- Important symbols: `MachineKCFIPass::run`.
- Dependencies: new machine pass manager.
- Integration role: machine-level CFI instrumentation/verification pass, likely placed late enough to see call targets and code layout constraints.
- Risks/invariants: CFI passes are correctness- and ABI-sensitive; header exposes no configuration, so policy lives elsewhere.
- Study notes: only the pass interface is visible here.
