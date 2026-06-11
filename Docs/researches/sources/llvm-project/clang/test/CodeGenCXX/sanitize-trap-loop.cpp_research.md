# Research: sources/llvm-project/clang/test/CodeGenCXX/sanitize-trap-loop.cpp

Source group: `group-005794-ac6c95118eb8`
Grouped report: `Docs/researches/groups/group-005794-ac6c95118eb8_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/sanitize-trap-loop.cpp`
Checks that sanitizer trap mode with `-fsanitize-trap-loop` lowers failure edges to `llvm.looptrap()` rather than ordinary trap emission, both for CFI vcall and signed overflow. It integrates sanitizer lowering with LLVM IR control-flow shape.
