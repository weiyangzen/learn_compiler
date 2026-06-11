# Research: sources/llvm-project/clang/test/AST/ast-dump-cxx2c-delete-with-message.cpp

Source group: `group-005014-167549e6fa97`
Grouped report: `Docs/researches/groups/group-005014-167549e6fa97_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-cxx2c-delete-with-message.cpp`
Purpose: verifies AST support for C++26-style deleted functions with messages. Methods `S::a`, templated `S::b`, and free `c()` should all dump as `delete` with attached `StringLiteral` messages `"foo"`, `"bar"`, `"baz"`. Integration is parsing/storage/printing of delete messages; risk is low but tied to a new language feature.
