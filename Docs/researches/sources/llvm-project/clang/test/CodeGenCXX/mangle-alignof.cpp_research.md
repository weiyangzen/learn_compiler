# Research: sources/llvm-project/clang/test/CodeGenCXX/mangle-alignof.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-alignof.cpp`
- Purpose: checks ABI-compat change in mangling `alignof` versus GNU `__alignof__` expressions.
- Important symbols/config: templates `f1`..`f4` instantiated on `int`; old/new ABI modes compared.
- Dependencies/integration: Itanium ABI, C++11, `-fclang-abi-compat=11` vs current.
- Risks/study notes: explicit compatibility test; highlights that only GNU `__alignof__` gets distinct newer mangling.
