# Research: sources/llvm-project/clang/test/SemaCXX/static-initializers.cpp

Source group: `group-006077-94f2e26d315d`
Grouped report: `Docs/researches/groups/group-006077-94f2e26d315d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/static-initializers.cpp`
Purpose: smoke test that ordinary static initialization in function scope and namespace scope is accepted. Important symbols: function `f`, local `static int a = f();`, and global `static int b = f();`. Dependencies/integration: `expected-no-diagnostics` confirms Clang accepts dynamic initialization of statics in these basic forms. Risks/study notes: minimal coverage; useful mainly as a “should not regress” sentinel.
