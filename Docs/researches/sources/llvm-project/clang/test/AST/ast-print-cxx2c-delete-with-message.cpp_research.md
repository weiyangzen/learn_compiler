# Research: sources/llvm-project/clang/test/AST/ast-print-cxx2c-delete-with-message.cpp

Source group: `group-005031-4251dbe5ccfd`
Grouped report: `Docs/researches/groups/group-005031-4251dbe5ccfd_research.md`

## `sources/llvm-project/clang/test/AST/ast-print-cxx2c-delete-with-message.cpp`
Purpose: validates pretty-printing of C++26-style deleted functions with messages. Important symbols are `S::a`, templated `S::b`, and free function `c`, each printed as `= delete("...")`. Integration role: printer regression for a new core language feature, including PCH roundtrip.
