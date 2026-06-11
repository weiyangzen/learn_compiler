# Research: sources/llvm-project/clang/test/Index/cxx17-structured-binding.cpp

Source group: `group-005829-6ad39068cf29`
Grouped report: `Docs/researches/groups/group-005829-6ad39068cf29_research.md`

## `sources/llvm-project/clang/test/Index/cxx17-structured-binding.cpp`
Purpose: AST regression for structured bindings in C++17. Risk/study: libclang reports these with `UnexposedDecl`/`UnexposedExpr` rather than richer dedicated cursor kinds, so this file captures current limitations and the exact shape clients must tolerate.
