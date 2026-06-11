# Research: sources/llvm-project/clang/test/SemaCXX/noreturn-vars.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/noreturn-vars.cpp`
Large flow-analysis test for inferring whether calling a function pointer preserves `[[noreturn]]` semantics. It covers constants, globals, assignments, branches, switches, parameters, and escaping through references/pointers. Integration is Sema/CFG reasoning about possible callees; main risk is path-sensitivity regressions causing missed or spurious “should not return” warnings.
