# Research: sources/llvm-project/llvm/lib/CodeGen/PatchableFunction.cpp

Source group: `group-006297-f6d05d29e448`
Grouped report: `Docs/researches/groups/group-006297-f6d05d29e448_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/PatchableFunction.cpp`
Purpose: inserts machine-level patchable prologue markers for functions with `patchable-function-entry` or `patchable-function` attributes.

Important symbols/configuration: `PatchableFunction::run` checks function attributes and inserts either `TargetOpcode::PATCHABLE_FUNCTION_ENTER` or `TargetOpcode::PATCHABLE_OP` with immediate `2`; for `"patchable-function"` it asserts the only supported string value is `"prologue-short-redirect"` and forces function alignment to 16.

Dependencies: uses `MachineFunction`, `MachineBasicBlock`, `BuildMI`, target instruction info, and pass registration. Legacy pass requires `NoVRegs`.

Integration role: backend support for runtime patching/probing schemes by reserving predictable prologue instruction bytes/alignment in final machine code.

Risks: behavior is attribute-driven and intentionally narrow; the debug assertion shows only one patching mode is implemented here. It mutates the first MBB unconditionally when attributes are present.

Study notes: the file is simple; the main external dependency is target lowering/MC support for the patchable opcodes inserted here.
