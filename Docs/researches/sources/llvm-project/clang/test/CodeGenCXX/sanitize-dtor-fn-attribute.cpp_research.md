# Research: sources/llvm-project/clang/test/CodeGenCXX/sanitize-dtor-fn-attribute.cpp

Source group: `group-005794-ac6c95118eb8`
Grouped report: `Docs/researches/groups/group-005794-ac6c95118eb8_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/sanitize-dtor-fn-attribute.cpp`
Verifies `__attribute__((no_sanitize_memory))` on a destructor suppresses dtor instrumentation for that destructor, while unaffected member/template destructors still instrument normally. The integration lesson is that suppression is per-function, not contagious to callees.
