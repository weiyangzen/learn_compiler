# Research: sources/llvm-project/clang/test/SemaCXX/lambda-attributes.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/lambda-attributes.cpp`
Purpose: ensures attributes on lambda call operators are preserved through template instantiation, AST dumping, and PCH serialization. Symbols/config: macro `PRESERVE`, template `f<T>()` with many lambdas using `preserve_most`, `cdecl`, and `[[clang::annotate_type]]`, plus `FileCheck` on AST dumps. Dependencies/integration: this is more AST/type-sugar preservation than ordinary Sema. Risks/study: especially relevant for attribute-carrying `FunctionProtoType` sugar and nested generic lambdas.
