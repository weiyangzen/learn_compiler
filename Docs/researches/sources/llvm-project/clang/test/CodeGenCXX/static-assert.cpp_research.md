# Research: sources/llvm-project/clang/test/CodeGenCXX/static-assert.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/static-assert.cpp`
Sanity test that `static_assert(true, "")` at namespace and function scope produces no diagnostics and does not disturb LLVM emission. Its purpose is small but important: CodeGen must tolerate semantic-only declarations cleanly.
