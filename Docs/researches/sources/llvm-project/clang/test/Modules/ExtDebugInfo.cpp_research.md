# Research: sources/llvm-project/clang/test/Modules/ExtDebugInfo.cpp

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/ExtDebugInfo.cpp`
Large debug-info integration test comparing modules and PCH behavior for forward declarations, explicit instantiations, local definitions, anonymous enums/namespaces, and imported entities. Important symbols come from `DebugCXX` plus local `PureFwdDecl`, `Specialized<int>::Member`, etc. Risk/study: extremely broad metadata golden; line numbers and DI flags are brittle.
