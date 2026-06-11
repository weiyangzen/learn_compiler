# Research: sources/llvm-project/clang/test/Sema/fp-eval-pragma.cpp

Source group: `group-006054-2cb2a6a25d76`
Grouped report: `Docs/researches/groups/group-006054-2cb2a6a25d76_research.md`

## `sources/llvm-project/clang/test/Sema/fp-eval-pragma.cpp`
Purpose: C++ test for `#pragma clang fp eval_method` semantics around `__FLT_EVAL_METHOD__` expansion and invalid pragma arguments. Important symbols/config: `-fexperimental-strict-floating-point`, `-emit-llvm`, pragma scopes in blocks and conditionals, and expected errors when expanding `__FLT_EVAL_METHOD__` inside changed scopes; integration role is frontend semantic validation before codegen; risk/study note: the preprocessor `#if __FLT_EVAL_METHOD__` case shows this is not only an expression-semantic rule.
