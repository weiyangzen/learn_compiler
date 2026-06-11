# Research: sources/llvm-project/clang/lib/Tooling/GuessTargetAndModeCompilationDatabase.cpp

Source group: `group-005007-e7a133de192e`
Grouped report: `Docs/researches/groups/group-005007-e7a133de192e_research.md`

## `sources/llvm-project/clang/lib/Tooling/GuessTargetAndModeCompilationDatabase.cpp`
Another adapter around `CompilationDatabase`, this one inferring target and driver mode from the program name in each compile command. `TargetAndModeAdderDatabase` delegates enumeration and applies `addTargetAndModeForProgramName` to non-empty command lines; `inferTargetAndDriverMode` exposes the wrapper. It integrates before tool execution so downstream Clang invocation reconstruction sees explicit target/mode flags even when the database omitted them. Risk is heuristic misclassification when the executable name is a wrapper, symlink, or otherwise not a reliable indicator.
