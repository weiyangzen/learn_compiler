# Research: sources/llvm-project/llvm/include/llvm/CodeGen/MIRParser/MIRParser.h

Source group: `group-006174-b1a454626014`
Grouped report: `Docs/researches/groups/group-006174-b1a454626014_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/MIRParser/MIRParser.h`
- Purpose: public MIR file parser facade around `MIRParserImpl`, covering embedded IR parsing plus machine-function materialization.
- Important API: `parseIRModule`, `parseMachineFunctions` into either `MachineModuleInfo` or new-PM analysis results; factories `createMIRParserFromFile` and `createMIRParser`.
- Dependencies/integration: ties MIR text buffers to LLVM `Module`, `MachineModuleInfo`, and optionally `ModuleAnalysisManager`; supports a `ProcessIRFunction` callback and `DataLayoutCallbackTy`.
- Risks/study notes: parser separates IR and MIR phases; callers must pre-register required analyses when populating new-PM machine-function results.
