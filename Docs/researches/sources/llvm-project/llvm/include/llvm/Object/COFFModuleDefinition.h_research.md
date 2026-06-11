# Research: sources/llvm-project/llvm/include/llvm/Object/COFFModuleDefinition.h

Source group: `group-006224-f8d5e382f2b5`
Grouped report: `Docs/researches/groups/group-006224-f8d5e382f2b5_research.md`

## `sources/llvm-project/llvm/include/llvm/Object/COFFModuleDefinition.h`
- Purpose: defines the parsed result of a Windows `.def` module-definition file and declares the parser entry point.
- Important symbols: `COFFModuleDefinition` stores exports plus image base/stack/heap/version/output/import-name fields; `parseCOFFModuleDefinition(...)` returns `Expected<COFFModuleDefinition>` with knobs for MinGW parsing and underscore decoration.
- Dependencies: depends directly on `COFFImportFile.h` because exports are represented as `COFFShortExport`; uses `COFF::MachineTypes` to make target-specific parsing decisions.
- Integration role: sits between textual `.def` files and later COFF import-library / linker configuration generation.
- Risks: the header notes parser results were historically written “directly” to config globals, so callers should verify current ownership/lifetime expectations in the implementation; target-specific options (`MingwDef`, `AddUnderscores`) imply output can vary materially across platforms/toolchains.
- Study notes: this file is only the data contract; the interesting policy is in the parser implementation not shown here.
