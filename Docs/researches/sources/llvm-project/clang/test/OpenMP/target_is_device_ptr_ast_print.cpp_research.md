# Research: sources/llvm-project/clang/test/OpenMP/target_is_device_ptr_ast_print.cpp

Source group: `group-005924-bf8082418c5f`
Grouped report: `Docs/researches/groups/group-005924-bf8082418c5f_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_is_device_ptr_ast_print.cpp`
- Purpose: AST-print regression for `is_device_ptr`, parallel to the `has_device_addr` printer test but for the older/different clause spelling.
- Important symbols/configuration: `SA::func`, template `tmain<T>`, and `main` cover pointers, references, arrays, struct arrays, and const arrays; checks ensure canonical printing like `this->k`, `this->rg`, and template specializations for `int` and `int *`.
- Dependencies: `-ast-print`, `-verify`, `-fopenmp`/`-fopenmp-simd`, and PCH replay.
- Integration role: keeps clause parsing/AST storage/pretty-printing stable for `is_device_ptr`, which is closely related to but distinct from `has_device_addr`.
- Risks/study notes: no diagnostics are expected here, so the file is primarily about print fidelity. Comparing it with the `has_device_addr` AST test is useful for understanding which clause-specific semantics are absent at the printer level.
