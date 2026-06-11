# Research: sources/llvm-project/llvm/lib/CodeGen/TargetOptionsImpl.cpp

Source group: `group-006315-9ce411b9558b`
Grouped report: `Docs/researches/groups/group-006315-9ce411b9558b_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/TargetOptionsImpl.cpp`
- Purpose: implements small target-independent `TargetOptions` policy queries used during frame lowering and debug-info emission.
- Important symbols/configuration:
  - `DisableFramePointerElim`: derives frame-pointer elimination policy from `MachineFrameInfo::getFramePointerPolicy()` and call presence.
  - `FramePointerIsReserved`: similar policy check, but for reserving the frame-pointer register.
  - `HonorSignDependentRoundingFPMath`: thin accessor over `HonorSignDependentRoundingFPMathOption`.
  - `ShouldEmitDebugEntryValues`: emits entry values only when target support is enabled and debugger tuning is not `SCE`, unless forcibly enabled by `EnableDebugEntryValues`.
- Dependencies:
  - Uses `MachineFunction`, `MachineFrameInfo`, and `DebuggerKind` from `TargetOptions`.
- Integration role:
  - Provides centralized policy used by frame lowering / prolog-epilog logic and debug-info generation without duplicating option decoding in targets.
- Risks:
  - Semantics rely on `FramePointerKind`; adding enum values requires updating both switches.
  - `ShouldEmitDebugEntryValues` intentionally mixes support gating with a testing override; callers should not assume emitted entry values imply full target/debugger support.
- Study notes:
  - This file is small but policy-critical: it translates stored options into backend behavior rather than owning the options themselves.
