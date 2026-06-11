# Research: sources/llvm-project/clang/test/OpenMP/target_has_device_addr_ast_print.cpp

Source group: `group-005924-bf8082418c5f`
Grouped report: `Docs/researches/groups/group-005924-bf8082418c5f_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_has_device_addr_ast_print.cpp`
- Purpose: AST-print regression for `has_device_addr`, ensuring printed clauses preserve canonical member/reference expressions and template instantiations.
- Important symbols/configuration: `SA::func`, `tmain<T>`, `main`, and `SomeKernel::apply` cover pointers, references, arrays, struct arrays, const arrays, array sections, and member accesses rewritten as `this->...`. `CHECK` blocks verify exact pretty-printed output.
- Dependencies: `-ast-print`, `-verify`, `-fopenmp`/`-fopenmp-simd`, and PCH replay.
- Integration role: validates parser + semantic representation + pretty-printer consistency for OpenMP 5.1 `has_device_addr`.
- Risks/study notes: `SomeKernel::apply` intentionally uses `has_device_addr(devPtr)` on a scalar member and checks `device(targetDev)` printing alongside it; array section printing (`da[1:3]`) is also part of the contract.
