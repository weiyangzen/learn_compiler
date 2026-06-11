# Research: sources/llvm-project/clang/test/PCH/cxx1y-init-captures.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/cxx1y-init-captures.cpp`
Purpose: regression for lambda init-captures and template-dependent lambda bodies through PCH. Important symbols are global `counter = [a(0)]() mutable { return a++; }`, template `f(T t) { [t(t)] { int n = t; }(); }`, and later calls including failing `f("foo")`. Dependencies/integration: init-capture AST nodes, mutable lambdas, and substitution diagnostics. Risk/study note: init-capture names shadowing params is a subtle parsing/lookup case.
