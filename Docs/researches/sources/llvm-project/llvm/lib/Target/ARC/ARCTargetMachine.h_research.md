# Research: sources/llvm-project/llvm/lib/Target/ARC/ARCTargetMachine.h

Source group: `group-006470-3b2ee163aaee`
Grouped report: `Docs/researches/groups/group-006470-3b2ee163aaee_research.md`

## `sources/llvm-project/llvm/lib/Target/ARC/ARCTargetMachine.h`
Declares `ARCTargetMachine`, owning a single `ARCSubtarget` and `TargetLoweringObjectFile`. Exposes pass-config creation, TTI access, object-file lowering, and machine-function-info allocation.

Integration role:
- Top-level entry point used by LLVM target registration and codegen pipeline setup.
- `getSubtargetImpl(const Function&)` still returns the same stored subtarget.

Study note:
- The design is simple compared to targets with function-specific subtarget caches.
