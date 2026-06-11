# Research: sources/llvm-project/clang/include/clang/Basic/BuiltinsX86_64.td

Source group: `group-004787-1c488073c011`
Grouped report: `Docs/researches/groups/group-004787-1c488073c011_research.md`

## `sources/llvm-project/clang/include/clang/Basic/BuiltinsX86_64.td`
This is the x86-64 builtin registry in TableGen form, mapping many intrinsics to prototypes, feature gates, headers, language modes, and semantic attributes. Important configuration patterns are `let Features = ...`, `RequiredVectorWidth<...>`, `Header = "intrin.h"`, `Languages = "ALL_MS_LANGUAGES"`, and attributes such as `Const`, `Constexpr`, `RequireDeclaration`, which drive frontend availability and codegen expectations. It builds on `BuiltinsX86Base.td` and feeds `BuiltinsX86_64.inc` generation via CMake/TableGen. Risks are high because prototypes, constant-argument markers, and feature strings must exactly match backend/headers/ABI expectations; this file also shows active ISA evolution (`avx10.2`, AMX, `uintr`, `usermsr`, `movrs`), so it is a good place to study how Clang stages new target intrinsics.
