# Research: sources/llvm-project/clang/test/CodeGenCXX/static-init-1.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/static-init-1.cpp`
Checks which namespace-scope variables generate runtime initializer calls and that the `func1` initializations appear exactly where expected among mixed `static` and non-`static` globals. `count`, `loader_*`, `func1`, and `func2` are the key pieces. The risk here is initializer ordering drift or accidental duplication when global-init emission is rearranged.
