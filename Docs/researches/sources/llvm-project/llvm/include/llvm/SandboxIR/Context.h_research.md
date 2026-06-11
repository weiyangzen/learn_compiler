# Research: sources/llvm-project/llvm/include/llvm/SandboxIR/Context.h

Source group: `group-006229-45868fe3e6c1`
Grouped report: `Docs/researches/groups/group-006229-45868fe3e6c1_research.md`

## `sources/llvm-project/llvm/include/llvm/SandboxIR/Context.h`
The central ownership and interning hub for SandboxIR. Key responsibilities are mapping LLVM values/modules/types to SandboxIR wrappers, managing the `Tracker` for reversible edits, creating wrappers for nearly every instruction kind, registering lifecycle/use callbacks (`EraseInstrCallback`, `CreateInstrCallback`, `MoveInstrCallback`, `SetUseCallback`), and exposing entry points like `createFunction`, `createModule`, `getType`, `getValue`, and save/revert/accept. Dependencies are deep: LLVM context, IR builder/foldering, dense maps, tracker machinery, and every wrapped SandboxIR node type; integration role is the authoritative bridge between mutable LLVM IR and the SandboxIR façade. Risks/study notes: lifetime/ownership is centralized here, detach/register flows are delicate, callback IDs share one counter across callback classes to catch mismatched deregistration, and partial creation is explicitly supported (`createFunction` need not populate whole modules), which matters for consumers assuming global completeness.
