# Research: sources/llvm-project/clang/tools/clang-installapi/Options.cpp

Source group: `group-006098-6c48b4e3bcd9`
Grouped report: `Docs/researches/groups/group-006098-6c48b4e3bcd9_research.md`

## `sources/llvm-project/clang/tools/clang-installapi/Options.cpp`
Purpose: parses installapi-specific options, filters/forwards remaining driver args, resolves headers/reexports, and constructs the `InstallAPIContext`. Important symbols/config: generated opt tables, `getArgListFromJSON`, `processDriverOptions`, `processInstallAPIXOptions`, `processXarchOption`, `processXplatformOption`, `processXprojectOption`, `processLinkerOptions`, `processFrontendOptions`, `processAndFilterOutInstallAPIOptions`, `getReexportedLibraries`, and `createContext`. Dependencies/integration: bridges the custom option grammar to Clang driver parsing, filesystem scanning, header globbing, Mach-O/TextAPI readers, alias lists, and the `DylibVerifier`. Risks/study notes: this file contains the highest policy density; two vector constructions (`CArgs(Storage.size())`, `ClangDriverArgs(ParsedArgs.size())`) look like reserve-vs-size mistakes that could inject null entries; header discovery/exclusion/umbrella ordering is a major integration path to study.
