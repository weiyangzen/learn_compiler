# Research: sources/llvm-project/clang/test/OpenMP/distribute_ast_print.cpp

Source group: `group-005849-5a45dd39f50f`
Grouped report: `Docs/researches/groups/group-005849-5a45dd39f50f_research.md`

## `sources/llvm-project/clang/test/OpenMP/distribute_ast_print.cpp`
Purpose: AST-print regression test for `#pragma omp distribute`, including interaction with `target` and `teams`, template instantiation, inheritance, dependent names, and PCH replay. It runs under both `-fopenmp` and `-fopenmp-simd`.

Important symbols/configuration: `S`, `S7<T>`, and `S8` are used to test name qualification rewriting inside clauses such as `private(a)`, `private(this->a)`, `private(T::a)`, `private(S7<S>::a)`, and `allocate(a)`. Template `tmain<T, N>` and `main` cover plain `distribute` and combined `target` + `teams` + `distribute` with `private`, `firstprivate`, and `collapse(2)`.

Dependencies/integration role: This exercises the OpenMP AST printer’s canonicalization of clause expressions in C++ class/template contexts. It also checks that combined directive stacks remain printed in the correct order across ordinary parsing and PCH deserialization.

Risks: Printer expectations are normalized rather than source-faithful, so implementation changes in dependent-name qualification or clause formatting will break checks. The file also depends on accepted but subtle clause rewrites like converting `allocate(a)` to `allocate(this->a)` in printed output.

Study notes: The most informative part is how Clang resolves member references in OpenMP clauses during printing: unqualified `a` inside member contexts becomes `this->a`, and base-class references may print as `this->S::a` or `this->S7<S>::a`. It is a useful reference for how distribute directives interact with C++ lookup and canonical expression rendering.
