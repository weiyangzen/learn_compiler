# Research: sources/llvm-project/clang/test/AST/function-alias.cpp

Source group: `group-005032-fa165dc8303b`
Grouped report: `Docs/researches/groups/group-005032-fa165dc8303b_research.md`

## `sources/llvm-project/clang/test/AST/function-alias.cpp`
Crash regression for function type comparison ignoring exception specs when a type alias is involved. `using F = int();` plus constexpr call flow through `g(F *p)` exercises `ASTContext::getFunctionTypeWithExceptionSpec` indirectly.
