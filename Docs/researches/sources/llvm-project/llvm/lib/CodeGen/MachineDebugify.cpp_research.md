# Research: sources/llvm-project/llvm/lib/CodeGen/MachineDebugify.cpp

Source group: `group-006290-4f74a99ddbba`
Grouped report: `Docs/researches/groups/group-006290-4f74a99ddbba_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/MachineDebugify.cpp`
- Purpose: attaches synthetic machine-level debug locations and `DBG_VALUE` instructions to stress debug-info preservation in CodeGen.
- Important symbols/configuration: `applyDebugifyMetadataToMachineFunction`; module pass `DebugifyMachineModule`; named metadata key `llvm.mir.debugify`; uses `TargetOpcode::DBG_VALUE`.
- Dependencies: IR-level debugify output must already exist (`DISubprogram`, `DbgVariableRecord`s). Uses `MachineInstrBuilder`, `MachineModuleInfo`, `TargetInstrInfo`, and `applyDebugifyMetadata`.
- Integration role: legacy `ModulePass` that walks IR functions, finds their `MachineFunction`s, stamps every `MachineInstr` with synthetic line info, and appends synthetic machine debug values.
- Risks: variable-to-register matching is deliberately approximate; DBG_VALUE insertion skips terminators and treats PHIs specially; repeated runs require stripping existing `llvm.mir.debugify` first.
- Study notes: the pass is intentionally synthetic, not semantically faithful. The main mechanism is “one line per MI” plus “one DBG_VALUE per def, else immediate constant”.
