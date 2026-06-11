# Research: sources/llvm-project/clang/test/AST/ast-dump-openmp-begin-declare-variant_5.c

Source group: `group-005018-3e5835c8c185`
Grouped report: `Docs/researches/groups/group-005018-3e5835c8c185_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-begin-declare-variant_5.c`
- **Purpose:** Verifies that variant dispatch still happens when functions are referenced through parenthesized names and address-of expressions used immediately as call targets.
- **Important symbols/config:** `main` calls `(also_after)()`, `(also_before)()`, `(&also_after)()`, `(&also_before)()`. AST shows `ParenExpr`, `UnaryOperator '&'`, and `PseudoObjectExpr` wrapping selected variant calls.
- **Dependencies/integration:** Depends on variant rewriting surviving syntactic wrappers around function designators.
- **Risks/study notes:** Useful for frontend lowering questions: the base spelling seen by the user remains in the primary call path, while the variant call is attached as the alternate semantic operation inside `PseudoObjectExpr`.
