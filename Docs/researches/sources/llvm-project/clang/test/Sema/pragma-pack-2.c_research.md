# Research: sources/llvm-project/clang/test/Sema/pragma-pack-2.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/pragma-pack-2.c`
Positive layout test for `#pragma pack` using `offsetof` and nested local structs. It demonstrates baseline alignment, `push/pop`, reset via `pack()`/`pack(0)`, and that function-scope pack state affects nested tags. This guards semantic/AST pack-state propagation.
