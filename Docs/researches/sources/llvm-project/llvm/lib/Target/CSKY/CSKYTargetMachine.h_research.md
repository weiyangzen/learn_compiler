# Research: sources/llvm-project/llvm/lib/Target/CSKY/CSKYTargetMachine.h

Source group: `group-006497-f6db93fdfb38`
Grouped report: `Docs/researches/groups/group-006497-f6db93fdfb38_research.md`

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYTargetMachine.h`
- Purpose: declaration of the `CSKYTargetMachine`.
- Important symbols/configuration: owns `TLOF`, a mutable `SubtargetMap`, and overrides `createPassConfig`, `getSubtargetImpl`, `getObjFileLowering`, and `createMachineFunctionInfo`.
- Dependencies: includes `CSKYSubtarget` and generic target-machine base classes.
- Integration role: container for backend-global state plus the factory for per-function subtargets.
- Risks: the deleted no-arg `getSubtargetImpl()` is deliberate and important; callers must be per-function aware because there is no safe default subtarget.
- Study notes: the header makes the backend’s object ownership model clear: one target machine, many cached subtargets.
