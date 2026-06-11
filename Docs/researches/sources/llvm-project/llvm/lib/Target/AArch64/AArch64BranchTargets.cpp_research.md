# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64BranchTargets.cpp

Source group: `group-006398-2a760be881a2`
Grouped report: `Docs/researches/groups/group-006398-2a760be881a2_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64BranchTargets.cpp`
- **Purpose:** machine-function hardening pass that inserts BTI landing pads at function entries and basic blocks that may be reached by indirect call/jump when Branch Target Identification is enabled.
- **Key symbols/config:** `AArch64BranchTargetsImpl::run`, `addBTI`; legacy/new PM wrappers; local BTI encoding constants `BTIBase`, `BTIC`, `BTIJ`, `BTIMask`.
- **Dependencies/integration:** depends on `AArch64FunctionInfo::branchTargetEnforcement()`, `AArch64Subtarget`, `MachineJumpTableInfo`, EH/WinCFI block properties, and `getBTIHintNum`. It runs in machine codegen before asm emission.
- **Heuristics:** function entry gets `CouldCall` when externally reachable or, on non-ELF, conservatively due to possible long-branch thunks; address-taken blocks and jump-table targets get `CouldJump`; EH pads may be treated as call or jump targets depending on WinCFI state.
- **Risks:** correctness relies on linker/runtime assumptions differing between ELF and non-ELF; insertion point skips EH labels, meta/CFI, and `EMITBKEY`; `PACIASP`/`PACIBSP` suppress BTI only for pure `BTI c`, not `BTI jc`.
- **Study notes:** focus on the `CouldCall`/`CouldJump` classification and the exact insertion point logic, especially the WinEH `.seh_nop` case.
