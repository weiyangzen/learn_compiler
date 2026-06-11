# Research: sources/llvm-project/clang/test/AST/ast-dump-openmp-begin-declare-variant_4.c

Source group: `group-005018-3e5835c8c185`
Grouped report: `Docs/researches/groups/group-005018-3e5835c8c185_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-begin-declare-variant_4.c`
- **Purpose:** Minimal CPU-kind variant test where only `also_before` has a variant and `also_after` remains ordinary.
- **Important symbols/config:** Base `also_before` is implicit with `OMPDeclareVariantAttr` pointing to `also_before[device={kind(cpu)}]`; `test` shows a plain `CallExpr` for `also_after` and `PseudoObjectExpr` for `also_before`.
- **Dependencies/integration:** Exercises one-sided variant dispatch within a small call graph.
- **Risks/study notes:** Good smallest example for learning how the AST differs between ordinary calls and variant-dispatched calls in the same return expression.
