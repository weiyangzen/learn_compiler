# Research: sources/llvm-project/clang/test/OpenMP/assumes_template_print.cpp

Source group: `group-005843-0124c125f944`
Grouped report: `Docs/researches/groups/group-005843-0124c125f944_research.md`

## `sources/llvm-project/clang/test/OpenMP/assumes_template_print.cpp`
- Purpose: tests AST printing of assumptions in the presence of class templates and differing instantiation order.
- Configuration: OpenMP and OpenMP-SIMD AST-print runs plus PCH round-trip; no codegen.
- Important symbols: template structs `S<T>` and `P<T>`, member `foo()` containing `#pragma omp parallel`, global `#pragma omp assumes ext_global_assumption`, scoped `#pragma omp begin assumes no_openmp`, callers `S_with_assumes_*`, `P_with_assumes_*`, `P_without_assumes()`.
- Dependencies: AST printer, template instantiation timing, assumption propagation onto functions/member functions, and PCH serialization.
- Integration role: documents current policy that assumptions may be dropped on instantiations when safe, and exposes duplication behavior when instantiation order differs.
- Risks: comments note ambiguity and a TODO about duplicated assumptions on `P<int>::foo`; this is explicitly unstable behavior under active design.
- Study notes: this file is mainly about propagation semantics rather than parsing; compare `S` vs `P` to understand how first-instantiation context affects printed assumptions.
