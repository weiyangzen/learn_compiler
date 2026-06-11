# Research: sources/llvm-project/clang/include/clang/Tooling/Refactoring/Rename/USRLocFinder.h

Source group: `group-004817-7aa4db8eb0fb`
Grouped report: `Docs/researches/groups/group-004817-7aa4db8eb0fb_research.md`

## `sources/llvm-project/clang/include/clang/Tooling/Refactoring/Rename/USRLocFinder.h`
- Declares APIs for turning USRs into rename edits or symbol occurrences within a translation unit.
- `createRenameAtomicChanges` returns concrete edits for a new name; `getOccurrencesOfUSRs` returns `SymbolOccurrences` for interactive or staged rename flows.
- Integration role: TU-local bridge between USR identity and source-edit generation.
