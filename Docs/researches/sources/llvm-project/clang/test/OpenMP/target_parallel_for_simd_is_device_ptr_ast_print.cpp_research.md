# Research: sources/llvm-project/clang/test/OpenMP/target_parallel_for_simd_is_device_ptr_ast_print.cpp

Source group: `group-005935-7046df0a23c3`
Grouped report: `Docs/researches/groups/group-005935-7046df0a23c3_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_simd_is_device_ptr_ast_print.cpp`
Purpose: AST-print regression for `is_device_ptr(...)` spelling and member/reference qualification.

Important symbols/configuration:
- `RUN:` uses `-ast-print` and PCH replay for both `-fopenmp` and `-fopenmp-simd`.
- Member function `SA::func` checks AST printer rewrites clause arguments as `this->...` for members and references.
- Template `tmain<T>` and `main` verify preserved printed form for pointers, pointer references, arrays, array refs, structs arrays, and const arrays.

Dependencies/integration role:
- Tests AST pretty-printing rather than codegen/diagnostics.
- Also implicitly validates PCH serialization of OpenMP clause AST nodes.

Risks:
- Printer formatting changes, even cosmetic, will break `FileCheck`.
- This file does not validate semantic legality beyond “expected-no-diagnostics”.

Study notes:
- Best reference here for how OpenMP clauses are reconstructed from AST in printed C++.
