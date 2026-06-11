# Research: sources/llvm-project/llvm/lib/Target/ARC/ARCMachineFunctionInfo.cpp

Source group: `group-006470-3b2ee163aaee`
Grouped report: `Docs/researches/groups/group-006470-3b2ee163aaee_research.md`

## `sources/llvm-project/llvm/lib/Target/ARC/ARCMachineFunctionInfo.cpp`
Implements the ARC per-function-info vtable anchor and cloning. `clone` simply copies ARC-specific state into the destination `MachineFunction`.

Integration:
- Used when LLVM duplicates machine functions or needs target-private state preservation.
- Works with `ARCTargetMachine::createMachineFunctionInfo`.

Study note:
- No extra logic beyond clone support; all interesting state lives in the header.
