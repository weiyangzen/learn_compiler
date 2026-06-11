# Research: sources/llvm-project/clang/test/CodeGen/attr-function-return.cpp

Source group: `group-005753-c2a9a2cb9504`
Grouped report: `Docs/researches/groups/group-005753-c2a9a2cb9504_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-function-return.cpp`
Purpose: verifies the same `function_return` lowering in C++ contexts: lambdas, member functions, and `extern "C"` declarations. Key symbols are `foo`, `bar`, `baz`, `Foo::foo`, `extern_c`, and the mangled lambda/member names matched by `FileCheck`. Integration is specifically about C++ entity kinds and mangling boundaries; study note is that unattributed lambdas should only inherit the global mode, while explicitly attributed ones override it.
