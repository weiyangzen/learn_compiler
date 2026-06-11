# Research: sources/llvm-project/llvm/include/llvm/SandboxIR/Tracker.h

Source group: `group-006230-19dfafd197bb`
Grouped report: `Docs/researches/groups/group-006230-19dfafd197bb_research.md`

## `sources/llvm-project/llvm/include/llvm/SandboxIR/Tracker.h`
Purpose: change-tracking and rollback infrastructure for SandboxIR mutations.

Important symbols/configuration: `Tracker` has states `Disabled`, `Record`, `Reverting`, supports nested checkpoints via `Snapshots`, and stores `IRChangeBase` objects. Change types model many specific mutations: `UseSet`, `UseSwap`, PHI add/remove, compare operand swap, erase/remove/move/insert instruction, generic setter templates, switch/catchswitch edits, shuffle mask edits, etc. Debug mode adds `IRSnapshotChecker` for structural IR equivalence checks.

Dependencies: depends on LLVM `IRBuilder`, `Instruction`, stable hashing, `PointerUnion`, and many SandboxIR instruction/value/use classes.

Integration role: this is the transaction layer enabling speculative transforms: `save()`, mutate through normal APIs, then `accept()` or `revert()`. Other SandboxIR mutators are expected to emit these change objects transparently.

Risks: correctness depends on every reversible mutation registering the right change object in the right order. Destructor enforcement means callers must resolve outstanding checkpoints. Nested snapshots and revert order are subtle. Many revert paths assume corresponding forward APIs exist and remain symmetric; comments note some operations elsewhere are intentionally not implemented because they are not revertible.

Study notes: the generic setter templates are the reusable backbone; the custom change classes mark exceptional cases where simple get/set symmetry is not enough. Debug snapshotting compares full textual IR per function, not just object identity.
