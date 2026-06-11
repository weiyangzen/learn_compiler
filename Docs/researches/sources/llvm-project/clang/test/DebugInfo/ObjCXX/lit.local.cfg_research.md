# Research: sources/llvm-project/clang/test/DebugInfo/ObjCXX/lit.local.cfg

Source group: `group-005803-e46718fd265c`
Grouped report: `Docs/researches/groups/group-005803-e46718fd265c_research.md`

## `sources/llvm-project/clang/test/DebugInfo/ObjCXX/lit.local.cfg`
Purpose: same gating logic as the ObjC variant, but for Objective-C++ tests. Dependencies are lit’s `config.available_features` and `config.unsupported`. Risk/study: duplicated policy means platform support changes require touching both files.
