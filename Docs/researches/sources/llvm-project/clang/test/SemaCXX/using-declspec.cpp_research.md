# Research: sources/llvm-project/clang/test/SemaCXX/using-declspec.cpp

Source group: `group-006080-1283b40a7db3`
Grouped report: `Docs/researches/groups/group-006080-1283b40a7db3_research.md`

## `sources/llvm-project/clang/test/SemaCXX/using-declspec.cpp`
- Purpose: MS compatibility test for `__declspec(align(...))` placement in C++ type syntax.
- Important symbols/config: trailing-return `auto func() -> __declspec(align(16)) int`, using-alias `AlignedTest`, cast expression, and typedef `Foo`.
- Dependencies/integration: parser attribute appertainment rules under `-fms-compatibility`.
- Risks/study notes: distinction is whether the declspec can attach to an actual declaration/type entity versus being ignored in a pure type-id context.
