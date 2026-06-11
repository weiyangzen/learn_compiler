# Research: sources/llvm-project/clang/test/Analysis/Checkers/WebKit/call-args-regression-traverse-decl-crash.cpp

Source group: `group-005034-1e2ff6045271`
Grouped report: `Docs/researches/groups/group-005034-1e2ff6045271_research.md`

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/call-args-regression-traverse-decl-crash.cpp`
Purpose: crash-only regression ensuring the checker handles a partial specialization declaration without diagnostics.  
Key symbols/deps: `template <class Class> struct T;` and `template <template <class> class Class, class Type> struct T<Class<Type>>`; integration role is AST traversal robustness, not semantic warning coverage.
