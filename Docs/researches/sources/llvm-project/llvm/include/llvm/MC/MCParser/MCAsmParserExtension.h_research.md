# Research: sources/llvm-project/llvm/include/llvm/MC/MCParser/MCAsmParserExtension.h

Source group: `group-006221-b5227fef6892`
Grouped report: `Docs/researches/groups/group-006221-b5227fef6892_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCParser/MCAsmParserExtension.h`
- Purpose and key symbols: extension/proxy layer for object-format and target parser add-ons. Provides `Initialize`, parser proxy helpers, static directive-dispatch template, utility hooks like `parseDirectiveCGProfile`, and factories such as `createDarwinAsmParser`, `createELFAsmParser`, and `createLFIAsmParser`.
- Integration, risks, study notes: extensions register extra directives against the shared `MCAsmParser` rather than replacing it. The wrapper is thin by design, so bugs usually come from extension/parser coordination rather than local state here.
