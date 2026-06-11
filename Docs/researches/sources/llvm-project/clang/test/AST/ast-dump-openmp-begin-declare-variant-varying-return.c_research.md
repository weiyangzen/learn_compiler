# Research: sources/llvm-project/clang/test/AST/ast-dump-openmp-begin-declare-variant-varying-return.c

Source group: `group-005018-3e5835c8c185`
Grouped report: `Docs/researches/groups/group-005018-3e5835c8c185_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-begin-declare-variant-varying-return.c`
- **Purpose:** Stress-test `begin declare variant` when base and variant overload sets differ in return type (`int` vs `float`) and when C/C++ overload mechanics differ.
- **Important symbols/config:** Four `RUN` modes cover C/C++ and `USE_FLOAT` on/off; macros choose `RETURN_TY` and expected values. Core AST artifacts are `OMPDeclareVariantAttr`, overloaded `also_before`/`also_after`, and `PseudoObjectExpr` only when variant dispatch is active.
- **Dependencies/integration:** Depends on OpenMP variant resolution, C `overloadable` attribute emulation, and C++ overload rules. Integration role is dispatch correctness at call sites and attribute attachment on base declarations.
- **Risks/study notes:** This file is the most semantically dense in the set. Study how FLOAT modes keep plain `CallExpr`s while INT modes introduce `PseudoObjectExpr` wrapping both base and selected variant call paths.
