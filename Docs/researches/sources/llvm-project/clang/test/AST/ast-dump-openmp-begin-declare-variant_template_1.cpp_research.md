# Research: sources/llvm-project/clang/test/AST/ast-dump-openmp-begin-declare-variant_template_1.cpp

Source group: `group-005019-3fcbed376be5`
Grouped report: `Docs/researches/groups/group-005019-3fcbed376be5_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-begin-declare-variant_template_1.cpp`
Purpose: verifies declare-variant behavior through templates and non-type template parameters in both C and C++ parsing modes. Key pieces are `test1<T>()`, which leaves `also_after` unresolved until instantiation, and `test2<also_before>()`, which checks that a function-pointer template argument still routes through the selected variant via `PseudoObjectExpr`. Dependencies/integration: relies on `-fopenmp`, AST dumping, and FileCheck validation of `OMPDeclareVariantAttr` on base decls and instantiated calls. Risks/study notes: sensitive to two-phase lookup and instantiation details, especially how Clang preserves both base and variant callees in the AST.
