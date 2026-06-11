# Research: sources/llvm-project/clang/test/AST/ByteCode/eval-order.cpp

Source group: `group-005012-7bdeffaf028c`
Grouped report: `Docs/researches/groups/group-005012-7bdeffaf028c_research.md`

## `sources/llvm-project/clang/test/AST/ByteCode/eval-order.cpp`
No-diagnostics sequencing regression for C++17 evaluation-order rules (`P0145R3`). The core helper is `seq_checker` plus `SEQ` macro, used to assert relative order for comma, conditional, logical, member-pointer, call, assignment/compound-assignment, subscripting, shifts, and several “in practice left-to-right” cases; this file integrates as a behavioral guard that the interpreter’s execution order matches C++ sequencing guarantees.
