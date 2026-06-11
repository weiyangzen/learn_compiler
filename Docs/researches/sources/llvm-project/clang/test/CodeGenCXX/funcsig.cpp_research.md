# Research: sources/llvm-project/clang/test/CodeGenCXX/funcsig.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/funcsig.cpp`
- Purpose: verifies MS `__FUNCSIG__` string materialization in both C and C++ modes.
- Important symbols/config: compiled once as C++ and once as C; covers no-prototype functions, normal functions, varargs, methods, and namespaced methods; checks exact string globals.
- Dependencies/integration: Win32 target with `-fms-extensions`; exercises predefined-expression lowering and MS ABI spelling.
- Risks/study notes: very brittle string-content test; useful for studying how language mode changes signature spelling (`funcNoProto()` vs `funcNoProto(void)`).
