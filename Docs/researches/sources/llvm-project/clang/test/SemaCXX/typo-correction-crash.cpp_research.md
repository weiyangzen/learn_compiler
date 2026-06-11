# Research: sources/llvm-project/clang/test/SemaCXX/typo-correction-crash.cpp

Source group: `group-006079-b9aa16f958c5`
Grouped report: `Docs/researches/groups/group-006079-b9aa16f958c5_research.md`

## `sources/llvm-project/clang/test/SemaCXX/typo-correction-crash.cpp`
Broad typo-correction crash/regression test in C++17, especially around `auto` return deduction, lambdas, nested-name-specifier correction, structured bindings, and malformed expressions. Important cases include discarded/erroneous return statements affecting deduced return type (`check1`, `check2`, `L1`, `L2`), a namespace-vs-member typo suggestion (`FooRecord::NestedNamespace` vs `BarNamespace::NestedNamespace`), and contexts that previously crashed during argument checking or range-for analysis. Integration role is resilient typo recovery without corrupting type deduction or later diagnostics. Main risk is over-aggressive correction changing semantic paths; several asserts verify the deduced fallback types remain stable after errors.
