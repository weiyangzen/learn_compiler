# Research: sources/llvm-project/clang/test/CodeGen/attr-noinline.cpp

Source group: `group-005753-c2a9a2cb9504`
Grouped report: `Docs/researches/groups/group-005753-c2a9a2cb9504_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-noinline.cpp`
Purpose: exercises statement-scoped `[[clang::noinline]]` and `[[msvc::noinline]]` on ordinary calls, comma expressions, lambdas, loops, and overloaded operators, while showing that function-level `[[clang::noinline]]` on `noi()` does not imply call-site attributes. Key symbols are `foo`, `ms_noi_check`, `noi`, `ms_noi`, `baz`, and `operator==`. Integration is expression-level attribute lowering to call instructions; risk is sensitivity to how Clang groups subexpression calls.
