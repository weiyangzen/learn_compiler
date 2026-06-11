# Research: sources/llvm-project/clang/test/APINotes/Inputs/Headers/UnsafeBufferUsage.h

Source group: `group-005010-3feb20662402`
Grouped report: `Docs/researches/groups/group-005010-3feb20662402_research.md`

## `sources/llvm-project/clang/test/APINotes/Inputs/Headers/UnsafeBufferUsage.h`
- Purpose: fixture for unsafe-buffer-usage annotation import.
- Important symbols: plain `unsafeFunc`, source-annotated `annotatedUnsafeFunc`, and source-annotated `falseAPINotesButAnnotatedUnsafeFunc`.
- Dependencies/integration: included by `unsafe-buffer-usage.cpp`.
- Risks/study notes: built to distinguish APINotes-added attributes from already-present source attributes.
