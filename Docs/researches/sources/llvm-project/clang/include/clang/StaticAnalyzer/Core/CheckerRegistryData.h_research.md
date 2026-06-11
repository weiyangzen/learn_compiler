# Research: sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/CheckerRegistryData.h

Source group: `group-004815-a12c57d1864a`
Grouped report: `Docs/researches/groups/group-004815-a12c57d1864a_research.md`

## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/CheckerRegistryData.h`
Purpose: shared registry data model for static-analyzer checkers/packages plus parsed command-line state, intentionally split from `CheckerRegistry` so Core/Checkers code can consume it. Important symbols are `CmdLineOption`, `CheckerInfo`, `PackageInfo`, `CheckerRegistryData`, and `checker_registry::binaryFind`; invariants are enforced with constructor `assert`s for option types/defaults/statuses and sorted collections for `binaryFind()`. Dependencies are LLVM ADTs and `CheckerManager`/`AnalyzerOptions`; integration role is enabling checker enablement, dependency tracking, package option inheritance, and printable registry views, with risk around unchecked function pointers (`ShouldRegister` must exist before `isEnabled/isDisabled`) and reliance on sorted `Checkers/Packages`.
