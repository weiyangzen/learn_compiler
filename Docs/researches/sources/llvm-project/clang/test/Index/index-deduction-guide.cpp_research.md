# Research: sources/llvm-project/clang/test/Index/index-deduction-guide.cpp

Source group: `group-005830-76f4619c8f1c`
Grouped report: `Docs/researches/groups/group-005830-76f4619c8f1c_research.md`

## `sources/llvm-project/clang/test/Index/index-deduction-guide.cpp`
C++17 source-symbol regression for deduction guides. It defines `declval`, forward-declares `Test`, and uses a guide `Test(C &) -> Test<T>` with a dependent default `decltype(declval<C>().d())`; checks assert symbol emission for `declval` and both `Test` forms, while explicitly forbidding a spurious `RelCall`. Study note: unevaluated context relation suppression is the real point.
