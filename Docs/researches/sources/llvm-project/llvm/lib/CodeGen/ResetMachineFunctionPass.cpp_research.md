# Research: sources/llvm-project/llvm/lib/CodeGen/ResetMachineFunctionPass.cpp

Source group: `group-006302-8067bb8e4224`
Grouped report: `Docs/researches/groups/group-006302-8067bb8e4224_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/ResetMachineFunctionPass.cpp`
- Purpose: fallback pass for failed GlobalISel that resets a `MachineFunction` to an initial state so another backend pipeline can retry selection.
- Important symbols: `ResetMachineFunction` pass fields `EmitFallbackDiag` and `AbortOnFailedISel`; `runOnMachineFunction` clears virtual register types on scope exit, checks `hasFailedISel`, optionally aborts, and either resets properties or fully `MF.reset()`s and reinitializes target-specific state.
- Dependencies: uses `MachineFunction` properties, `MachineRegisterInfo`, target callbacks, `StackProtector` preservation, and `DiagnosticInfoISelFallback` for optional diagnostics.
- Integration role: intended as a pipeline bridge when GlobalISel fails; the empty-function fast path only clears the failed property to avoid teardown cost.
- Risks: this pass deliberately mutates broad per-function backend state; any analysis not rebuilt later would be stale. The scope-exit type clearing happens regardless of success/failure path.
- Study notes: distinguish the two reset modes: metadata/property-only for empty `MF`, full backend object reset plus target reinit otherwise.
