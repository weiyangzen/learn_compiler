# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64StackTaggingPreRA.cpp

Source group: `group-006420-0d068497feda`
Grouped report: `Docs/researches/groups/group-006420-0d068497feda_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64StackTaggingPreRA.cpp`
Purpose: pre-register-allocation machine pass that cleans up AArch64 stack-tagging pseudos and reduces their register cost.

Important symbols/configuration:
- Hidden flags: `stack-tagging-unchecked-ld-st` (`never/safe/always`) and `stack-tagging-first-slot-opt`.
- `ReTags` collects `AArch64::TAGPstack` pseudos.
- `mayUseUncheckedLoadStore()` decides whether tagged load/store uses can be rewritten safely based on frame shape.
- `uncheckUsesOf()` recursively follows copy chains and converts eligible memory ops from tagged-register addressing back to frame-index operands marked `AArch64II::MO_TAGGED`.
- `findFirstSlotCandidate()` scores `(FI, Tag)` pairs and tries to pin one tagged slot at base offset 0 so `ADDG` materialization can be removed.
- If the chosen slot already has tag 0, or after tag swapping, `TAGPstack` can become a simple `COPY`.

Dependencies/integration:
- Uses `MachineFunction`, `MachineFrameInfo`, `MachineRegisterInfo`, `AArch64FunctionInfo`, `AArch64InstrInfo`, `AArch64RegisterInfo`.
- Runs in the ILP/mid-machine pipeline before regalloc; both legacy and new-pass-manager entry points are provided.

Risks:
- “Safe” unchecked load/store mode uses a coarse frame-size estimate (`< 0xf00`) and rejects var-sized allocas; it is conservative but heuristic.
- Recursive copy-following in `uncheckUsesOf()` assumes SSA virtual-register structure is well-formed.
- First-slot optimization mutates tag assignments across slots; correctness depends on tags being interchangeable at this phase.
- Preallocated local-stack objects are excluded from first-slot pinning.

Study notes:
- The pass does not create stack tags; it canonicalizes uses of existing `TAGPstack` pseudos.
- The scoring logic intentionally ignores STG-family uses and focuses on uses that still benefit from a zero-offset tagged base.
