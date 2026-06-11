# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_is_device_ptr_ast_print.cpp

Source group: `group-005951-c58928dc9595`
Grouped report: `Docs/researches/groups/group-005951-c58928dc9595_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_is_device_ptr_ast_print.cpp`
- Purpose: AST-printing/pretty-print regression test for `is_device_ptr` clauses, ensuring Clang preserves and prints rewritten member access and template instantiations correctly.
- Configuration: runs `-ast-print` with `-fopenmp` and `-fopenmp-simd`, plus PCH round-trips; `expected-no-diagnostics` means the interest is printed output, not errors.
- Important symbols: member-heavy `SA::func`, template `tmain<T>`, concrete `main`, and supporting aggregates `ST`, `SB`, `SC`, `SD`, `S6`; `FileCheck` matches rewritten forms like `this->k`, `this->aa`, and instantiated template bodies.
- Dependency surface: depends on Clang AST serialization/deserialization, OpenMP clause AST nodes, pretty-printer behavior for references/arrays/member expressions, and template specialization printing.
- Integration role: confirms that valid `is_device_ptr` operands include pointers, pointer references, arrays, array references, object arrays, and const arrays, and that printing keeps semantic rewrites visible after AST transformations and PCH import.
- Risks/edge cases covered: member references through `this`, typedef-backed arrays (`arr`, `STarr`), `auto &` aliases, template substitution for `T=int` and `T=int*`, and mixed scalar/pointer instantiations that alter printed types of `da`, `k`, and `z`.
- Study notes: this file complements the message tests by showing accepted forms only. The `CHECK` lines are useful for learning how Clang normalizes OpenMP clauses in printed C++: class members become explicit `this->...`, while local aliases such as `raa` and `rh` are preserved as written.
