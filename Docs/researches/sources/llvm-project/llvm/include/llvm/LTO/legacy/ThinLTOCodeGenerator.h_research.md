# Research: sources/llvm-project/llvm/include/llvm/LTO/legacy/ThinLTOCodeGenerator.h

Source group: `group-006220-9133c107aaad`
Grouped report: `Docs/researches/groups/group-006220-9133c107aaad_research.md`

## `sources/llvm-project/llvm/include/llvm/LTO/legacy/ThinLTOCodeGenerator.h`
Purpose: legacy ThinLTO front-end API for linker/plugin-style clients that collect bitcode modules, configure ThinLTO/codegen, and run the pipeline once. Important symbols: `ThinLTOCodeGenerator`, private `TargetMachineBuilder`, cache setters, stage-isolation APIs like `linkCombinedIndex`, `promote`, `crossModuleImport`, `internalize`, `optimize`, and `writeGeneratedObject`. Dependencies: `llvm-c/lto.h`, `lto::InputFile`, `ModuleSummaryIndex`, `TargetMachine`, `MemoryBuffer`, cache pruning policy, target triple/options. Integration role: bridges linker inputs to ThinLTO summary linking/import/internalization/codegen, with optional cache and temp/object persistence. Risks/study notes: one-shot lifecycle is explicit; output location is mutually exclusive between in-memory buffers and saved object paths; option setters clamp/ignore some values (`OptLevel`, cache sizes), and correctness depends on symbol preservation/cross-reference sets being populated accurately.
