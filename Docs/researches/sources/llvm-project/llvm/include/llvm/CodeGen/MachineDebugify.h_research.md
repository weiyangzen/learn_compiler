# Research: sources/llvm-project/llvm/include/llvm/CodeGen/MachineDebugify.h

Source group: `group-006175-d344c939420e`
Grouped report: `Docs/researches/groups/group-006175-d344c939420e_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineDebugify.h`
- Purpose: declares the helper that attaches synthetic debug metadata to `MachineFunction` state for debug-info preservation testing.
- Important symbols: `applyDebugifyMetadataToMachineFunction(DIBuilder&, Function&, function_ref<MachineFunction*(Function&)>)`.
- Dependencies/integration: depends on IR-side `DIBuilder`, `Function`, and machine-side `MachineFunction`; the callback bridges from IR `Function` to an already-created `MachineFunction`.
- Risks: debugify utilities are only as good as the supplied `MachineFunction` lookup; because this is declaration-only, lifetime/ownership of inserted metadata is not visible here.
- Study notes: this is machine-level debugify, not the more common IR-only variant; the API shape makes it reusable in both legacy and new pass managers.
