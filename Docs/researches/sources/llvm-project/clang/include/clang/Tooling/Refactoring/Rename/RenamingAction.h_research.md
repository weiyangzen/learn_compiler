# Research: sources/llvm-project/clang/include/clang/Tooling/Refactoring/Rename/RenamingAction.h

Source group: `group-004817-7aa4db8eb0fb`
Grouped report: `Docs/researches/groups/group-004817-7aa4db8eb0fb_research.md`

## `sources/llvm-project/clang/include/clang/Tooling/Refactoring/Rename/RenamingAction.h`
- Declares rename execution helpers and refactoring rules for local/qualified renames plus bulk USR-driven renaming.
- Key pieces: `RenamingAction`, `RenameOccurrences`, `QualifiedRenameRule`, `createRenameReplacements`, and `QualifiedRenamingAction`; results are expressed as `AtomicChange`s or file-to-`Replacements` maps.
- Integration/risk: rename paths rely on `NamedDecl` identity and symbol-occurrence discovery elsewhere; rule initiation returns `Expected<>`, so failure modes are first-class.
