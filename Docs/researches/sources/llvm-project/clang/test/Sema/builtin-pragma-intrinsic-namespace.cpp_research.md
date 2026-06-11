# Research: sources/llvm-project/clang/test/Sema/builtin-pragma-intrinsic-namespace.cpp

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/builtin-pragma-intrinsic-namespace.cpp`
Purpose: MSVC `#pragma intrinsic` lookup test across namespace scopes and optional `extern "C"`. `_umul128` is declared once, pragmas are placed outside/inside/inside nested anonymous namespaces, and `foo` calls it. Integration role: ensures pragma intrinsic mapping is attached regardless of surrounding namespace nesting.
