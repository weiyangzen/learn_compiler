# Research: sources/llvm-project/clang/lib/InstallAPI/Frontend.cpp

Source group: `group-004944-d5deee9bf92f`
Grouped report: `Docs/researches/groups/group-004944-d5deee9bf92f_research.md`

## `sources/llvm-project/clang/lib/InstallAPI/Frontend.cpp`
- Purpose: stores frontend-derived symbol records with source/availability/header metadata and provides helper functions for synthesized include buffers and library lookup.
- Important symbols/configuration: `FrontendRecordsSlice::addGlobal/addObjCInterface/addObjCCategory/addObjCIVar` pair Mach-O records with `FrontendAttrs`. `InstallAPIContext::findAndRecordFile` and `addKnownHeader` map physical files or include names to `HeaderType`. `createInputBuffer` synthesizes a source file of `#include`/`#import` directives per header type and language mode. `findLibrary` searches `.tbd` first, then binaries, across framework/library/search paths.
- Dependencies: `Frontend.h`, `FrontendRecords.h`, preprocessor header-search info, file manager, path utilities, and Mach-O record classes.
- Integration role: this is the glue between parsed AST declarations, their originating headers, and subsequent verification/export assembly.
- Risks/study notes: header classification falls back from file identity to include-name matching, which is useful for relocated headers but can misassociate duplicates. `findLibrary` intentionally mirrors linker-ish search behavior, including special handling for embedded framework dylibs.
