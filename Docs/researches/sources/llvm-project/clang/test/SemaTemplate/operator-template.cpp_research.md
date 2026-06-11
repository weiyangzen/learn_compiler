# Research: sources/llvm-project/clang/test/SemaTemplate/operator-template.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/operator-template.cpp`
Checks overloaded operator templates where one parameter uses a dependent qualified type, plus C++20 partial ordering with rewritten `<=>`. `operator==(A<X>, typename A<X>::Y)` is accepted, `operator==(B<X>*, typename B<X>::Y)` is rejected because neither operand is class/enum, and `CompareOrdering` ensures reversal is considered in partial ordering. Integration role is operator template declaration validity and overload resolution.
