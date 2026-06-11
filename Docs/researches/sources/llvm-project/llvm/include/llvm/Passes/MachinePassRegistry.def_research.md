# Research: sources/llvm-project/llvm/include/llvm/Passes/MachinePassRegistry.def

Source group: `group-006226-e05f9e594f56`
Grouped report: `Docs/researches/groups/group-006226-e05f9e594f56_research.md`

## `sources/llvm-project/llvm/include/llvm/Passes/MachinePassRegistry.def`
Purpose: X-macro registry of target-independent new-PM codegen analyses and passes, including parameterized pass parsers and temporary dummy wrappers. Important symbols/configuration: `MODULE_ANALYSIS`, `MODULE_PASS`, `FUNCTION_ANALYSIS`, `LOOP_PASS`, `MACHINE_FUNCTION_ANALYSIS`, `MACHINE_FUNCTION_PASS`, `MACHINE_FUNCTION_PASS_WITH_PARAMS`, plus dummy tables for not-yet-ported passes. Dependencies: consumed by including code such as `CodeGenPassBuilder.h`; pass constructors and parser helpers named here must exist. Integration role: central declarative list used to generate pass registration/lookup/build logic without hardcoding each pass in multiple places. Risks/study notes: ordering and exact pass names are ABI-like for pipeline text interfaces; the split between real and `DUMMY_*` entries shows ongoing migration, so some passes advertise names but currently behave as inert placeholders under new PM wrappers.
