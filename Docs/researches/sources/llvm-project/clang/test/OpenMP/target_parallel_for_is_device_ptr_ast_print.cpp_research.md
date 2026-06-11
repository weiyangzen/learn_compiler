# Research: sources/llvm-project/clang/test/OpenMP/target_parallel_for_is_device_ptr_ast_print.cpp

Source group: `group-005933-4f940ce8a434`
Grouped report: `Docs/researches/groups/group-005933-4f940ce8a434_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_is_device_ptr_ast_print.cpp`
- Purpose: AST printer regression test ensuring `is_device_ptr(...)` is reconstructed correctly, especially member access rewritten through `this->` and template instantiations preserved.
- Important symbols/config: `SA::func`, template `tmain<T>`, typedefs `arr`/`STarr`, member refs `k/z/aa/raa/g/rg/da`, and `CHECK` lines against pretty-printed source for class members, template specializations, and `main`.
- Dependencies: `-ast-print`, PCH reuse, C++11 auto/reference semantics, and OpenMP clause AST serialization/printing.
- Integration role: verifies source-to-AST-to-source fidelity for `is_device_ptr`, including implicit member qualification.
- Risks/study notes: printer formatting changes can break checks; this file tests presentation fidelity, not semantic acceptance.
