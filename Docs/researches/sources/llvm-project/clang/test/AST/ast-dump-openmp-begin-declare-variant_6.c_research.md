# Research: sources/llvm-project/clang/test/AST/ast-dump-openmp-begin-declare-variant_6.c

Source group: `group-005018-3e5835c8c185`
Grouped report: `Docs/researches/groups/group-005018-3e5835c8c185_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-begin-declare-variant_6.c`
- **Purpose:** Ensures non-applicable variants are ignored entirely when traits do not match the current compiler (`vendor(ibm)` here).
- **Important symbols/config:** Variant block defines `also_after`/`also_before`, but the AST dump checks only base definitions and plain calls in `main`; there are no `OMPDeclareVariantAttr`-driven pseudo-object calls in the checked output.
- **Dependencies/integration:** Depends on applicability filtering before AST call rewriting.
- **Risks/study notes:** Important negative test: non-matching variants should not affect overload/callee selection or create visible dispatch scaffolding.
