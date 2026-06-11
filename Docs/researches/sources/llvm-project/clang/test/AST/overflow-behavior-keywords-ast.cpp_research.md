# Research: sources/llvm-project/clang/test/AST/overflow-behavior-keywords-ast.cpp

Source group: `group-005033-94d3aa124d8a`
Grouped report: `Docs/researches/groups/group-005033-94d3aa124d8a_research.md`

## `sources/llvm-project/clang/test/AST/overflow-behavior-keywords-ast.cpp`
Feature test for experimental overflow-behavior-qualified integer types. It verifies that attribute syntax `__attribute__((overflow_behavior(...)))` and keyword syntax `__ob_wrap` / `__ob_trap` both produce the same dumped type spelling (`'__ob_wrap int'`, `'__ob_trap int'`); the dependency is `-fexperimental-overflow-behavior-types`, so this is a language-extension AST surface test.
