# Research: sources/llvm-project/clang/test/AST/ast-dump-openmp-begin-declare-variant_reference.cpp

Source group: `group-005019-3fcbed376be5`
Grouped report: `Docs/researches/groups/group-005019-3fcbed376be5_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-begin-declare-variant_reference.cpp`
Purpose: AST-dump regression for `#pragma omp begin/end declare variant` when variant/base matching depends on reference qualifiers, overload sets, and template-generated `move` calls. Important symbols are the local `remove_reference`/`move` utilities, `also_before`/`also_after` overload families, and `OMPDeclareVariantAttr` checks that distinguish implicit variant decls from inherited attrs on later matching definitions. Integration role: exercises Clang’s OpenMP variant resolution plus AST `PseudoObjectExpr` modeling of base-call plus selected variant-call. Risks/study notes: very brittle to AST printer naming, overload ranking, and value-category handling; the tests specifically prove some overloads must not match (`float&` vs `float&&`) while others do (`double&`, `short&&`).
