# Research: sources/llvm-project/clang/include/clang/Tooling/Refactoring/Rename/USRFindingAction.h

Source group: `group-004817-7aa4db8eb0fb`
Grouped report: `Docs/researches/groups/group-004817-7aa4db8eb0fb_research.md`

## `sources/llvm-project/clang/include/clang/Tooling/Refactoring/Rename/USRFindingAction.h`
- Declares the action that finds all relevant USRs for selected source offsets or qualified names.
- Includes canonicalization helpers (`getCanonicalSymbolDeclaration`, `getUSRsForDeclaration`) and `USRFindingAction`, which stores resulting spelling names, grouped USR lists, and an error flag.
- Study note: constructor accepts a `Force` flag, suggesting callers can override some normal failure conditions.
