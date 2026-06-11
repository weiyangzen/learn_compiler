# Research: sources/llvm-project/clang/test/Analysis/clang-suppress/lambdas.cpp

Source group: `group-005038-4366cf538ddb`
Grouped report: `Docs/researches/groups/group-005038-4366cf538ddb_research.md`

## `sources/llvm-project/clang/test/Analysis/clang-suppress/lambdas.cpp`
Exercises how `[[clang::suppress]]` propagates into lambda bodies across blocks, methods, templates, namespaces, captures, IILEs, nested lambdas, and generic lambdas. Symbols `B_SuppressedClass`, `SuppressedNS`, `tmpl_func_with_lambda`, `H_SuppressedTmpl`, and the selective variable-level attribute show the integration points; the dependency is the analyzer’s handling of synthesized lambda call operators. Study note: this file checks both reachability diagnostics and memory errors, so suppression must cover the generated closure method body, not just the enclosing syntax.
