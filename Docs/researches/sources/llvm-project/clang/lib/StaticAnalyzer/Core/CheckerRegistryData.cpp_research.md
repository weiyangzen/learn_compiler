# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Core/CheckerRegistryData.cpp

Source group: `group-005001-55d3295de755`
Grouped report: `Docs/researches/groups/group-005001-55d3295de755_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Core/CheckerRegistryData.cpp`
- Purpose: maintains registry metadata for available checkers/packages/options and prints user-facing help.
- Important symbols:
  - dump helpers for `CmdLineOption`, `CheckerInfo`, `PackageInfo`.
  - `getMutableCheckersForCmdLineArg`: binary-searches sorted checker list and expands package names using `PackageSizes`.
  - printers: `printCheckerWithDescList`, `printEnabledCheckerList`, `printCheckerOptionList`.
  - helper `isInPackage` and `PackageSeparator='.'`.
- Dependencies: `CheckerRegistryData.h`, `AnalyzerOptions`, `checker_registry::binaryFind`, LLVM `Twine`, `StringMap`.
- Integration role: bridges static checker metadata to CLI/UI behavior such as `-analyzer-checker-help` and option help output.
- Risks:
  - relies on sorted `Checkers` and correct `PackageSizes`; bad registry construction would break lookup ranges.
  - visibility rules for hidden/alpha/developer options are encoded here, so policy changes require careful edits.
- Study notes: this file is presentation/lookup logic only; it does not instantiate or execute checkers.
