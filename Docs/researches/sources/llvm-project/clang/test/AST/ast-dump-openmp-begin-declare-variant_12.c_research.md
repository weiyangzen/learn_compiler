# Research: sources/llvm-project/clang/test/AST/ast-dump-openmp-begin-declare-variant_12.c

Source group: `group-005018-3e5835c8c185`
Grouped report: `Docs/researches/groups/group-005018-3e5835c8c185_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-begin-declare-variant_12.c`
- **Purpose:** Verifies overload-set-aware variant selection when some overloads have variants and one (`float`) intentionally does not.
- **Important symbols/config:** C uses `__attribute__((overloadable))`; C++ relies on language overloading. Base overloads exist for `void`, `int`, `float`, `double`, `long`; variant block omits `float`. Calls in `main` therefore mix `PseudoObjectExpr`-based variant dispatch for covered overloads with a plain `CallExpr` for `float`.
- **Dependencies/integration:** Depends on overload resolution happening before or alongside variant mapping, and on per-overload `OMPDeclareVariantAttr`.
- **Risks/study notes:** This is the cleanest file for seeing partial coverage of an overload set. The missing `float` specialization is deliberate and should remain a direct base call.
