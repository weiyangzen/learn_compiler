# Research: sources/llvm-project/clang/test/Modules/msvc-vector-deleting-destructors.cpp

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/msvc-vector-deleting-destructors.cpp`
Purpose/role: codegen regression for MSVC vector-deleting destructor emission when classes come from modules. Important symbols/configuration: includes `msvc-vector-deleting-dtors.h`, calls in-module delete helpers and plain `delete[]`, and checks emitted IR/mangled names for 32-bit and 64-bit Windows, including sized delete calls and class/global delete selection. Dependencies/integration: `%S/Inputs/msvc-vector-deleting-dtors`. Risks/study notes: ABI-sensitive and therefore high risk for codegen regressions.
