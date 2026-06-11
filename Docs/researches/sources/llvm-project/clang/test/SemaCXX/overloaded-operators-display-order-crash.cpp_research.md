# Research: sources/llvm-project/clang/test/SemaCXX/overloaded-operators-display-order-crash.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/overloaded-operators-display-order-crash.cpp`
Regression for diagnostic stability: ambiguous / no-matching overload notes should be ordered sensibly and Clang must not crash while formatting them. `ambig`, `bad_conversion`, and `bad_deduction` are the three scenarios. Integration is diagnostic ranking / display, not core selection itself.
