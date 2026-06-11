# Research: sources/llvm-project/llvm/lib/Target/ARC/ARCISelLowering.h

Source group: `group-006470-3b2ee163aaee`
Grouped report: `Docs/researches/groups/group-006470-3b2ee163aaee_research.md`

## `sources/llvm-project/llvm/lib/Target/ARC/ARCISelLowering.h`
Declares the ARC target-lowering interface. It exposes the main custom lowering hooks and private helpers for call/return/formal-argument lowering plus several DAG customizations.

Important symbols:
- `Subtarget` reference is cached.
- Overrides include `LowerOperation`, `ReplaceNodeResults`, `PerformDAGCombine`, legality query `isLegalAddressingMode`, and call/return/formal-arg lowering.

Integration role:
- This is the bridge between LLVM IR DAG semantics and ARC-specific SD nodes / ABI rules.
- `mayBeEmittedAsTailCall` is explicitly overridden to keep tail calls disabled.

Study note:
- All implementation details of ARC ABI and custom op lowering are in the `.cpp`; the header mainly enumerates extension points.
