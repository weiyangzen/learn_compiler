# Research: sources/llvm-project/clang/include/clang/Frontend/LayoutOverrideSource.h

Source group: `group-004803-90130392681e`
Grouped report: `Docs/researches/groups/group-004803-90130392681e_research.md`

## `sources/llvm-project/clang/include/clang/Frontend/LayoutOverrideSource.h`
- Purpose: test-oriented `ExternalASTSource` that overrides record layout information from dumped layout text.
- Important symbols: nested `Layout` stores size, alignment, base offsets, vbase offsets, and field offsets; `Layouts` maps record names to overrides; `layoutRecordType()` is the override hook used by semantic/AST layout queries.
- Dependencies/integration/risk/study notes: input format is explicitly the output of `-fdump-record-layouts`; this is not general production functionality. The file matters for studying Clang’s external-AST customization path and how layout-sensitive codegen/ABI tests can inject alternative record layout data.
