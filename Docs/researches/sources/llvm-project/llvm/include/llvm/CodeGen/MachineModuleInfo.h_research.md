# Research: sources/llvm-project/llvm/include/llvm/CodeGen/MachineModuleInfo.h

Source group: `group-006176-5512f4f27b7d`
Grouped report: `Docs/researches/groups/group-006176-5512f4f27b7d_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineModuleInfo.h`
- Purpose: owns module-scope machine-codegen state, especially `MachineFunction` ownership, `MCContext`, and target-specific per-module side data.
- Important symbols: `MachineModuleInfoImpl` is the extensibility base with deterministic stub-sorting helpers; `MachineModuleInfo` stores target/context/module pointers, the IR-`Function` to `MachineFunction` map, unique numbering, and `getOrCreateMachineFunction`/`deleteMachineFunctionFor`/`insertFunction`; `getObjFileInfo<T>` lazily materializes a target-specific `MachineModuleInfoImpl`; wrapper and analysis classes expose legacy/new-PM interfaces.
- Dependencies: `DenseMap`, `PointerIntPair`, `MCContext`, `MCSymbol`, IR pass manager, `TargetMachine`.
- Integration role: the owner of machine functions across the codegen pipeline and the anchor point for object-format-specific state.
- Risks: new-PM note explicitly says clients should not use `getOrCreateMachineFunction` directly in analysis-driven code; `MachineModuleAnalysis` intentionally does not own MMI, so lifetime discipline matters.
- Study notes: this is one of the major bridge layers between IR-level pass infrastructure and MIR/code-emission state.
