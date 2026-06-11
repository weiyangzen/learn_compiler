# Research: sources/llvm-project/clang/test/PCH/builtin-is-constant-evaluated.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/builtin-is-constant-evaluated.cpp`
Purpose: broad regression for `__builtin_is_constant_evaluated()` in globals, locals, constexpr contexts, and across C++98/11/20 with and without PCH. Important symbols are globals `a`..`e`, function `f()`, and IR checks distinguishing constant-folded globals from runtime locals. Dependencies/integration: language-mode-dependent constant evaluation, AST serialization, and CodeGen. Risk/study note: one of the richer semantic/codegen PCH tests; easy to regress by changing evaluation context rules.
