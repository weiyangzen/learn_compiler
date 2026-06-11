# Research: sources/llvm-project/clang/include/clang/InstallAPI/HeaderFile.h

Source group: `group-004803-90130392681e`
Grouped report: `Docs/researches/groups/group-004803-90130392681e_research.md`

## `sources/llvm-project/clang/include/clang/InstallAPI/HeaderFile.h`
- Purpose: InstallAPI model for headers plus header globbing/helpers.
- Important symbols/configuration: `HeaderType` (`Public`, `Private`, `Project`, `Unknown`), `HeaderFile` flags (`Excluded`, `Extra`, `Umbrella`), include-name logic, ordering rules, `HeaderGlob`, `createIncludeHeaderName()`, `isHeaderFile()`, and `enumerateFiles()`.
- Integration/risk/study notes: ordering and include-name derivation matter because InstallAPI decides which declarations belong in public/private API based on header access and include form. The custom `<` ordering is a notable policy choice for parse success.
