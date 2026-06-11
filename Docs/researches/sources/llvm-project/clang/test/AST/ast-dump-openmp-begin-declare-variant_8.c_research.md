# Research: sources/llvm-project/clang/test/AST/ast-dump-openmp-begin-declare-variant_8.c

Source group: `group-005018-3e5835c8c185`
Grouped report: `Docs/researches/groups/group-005018-3e5835c8c185_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-begin-declare-variant_8.c`
- **Purpose:** Another score-ordering regression parallel to `_3.c`, checking that the selected `also_before` variant is the llvm implementation variant while `also_after` uses its score-0 llvm variant.
- **Important symbols/config:** Structure mirrors `_3.c`: CPU-kind variant for `also_before`, score-0 llvm variant for `also_after`, score-100 llvm variant for `also_before`. Calls in `test` become `PseudoObjectExpr`s for both names.
- **Dependencies/integration:** Same OpenMP trait-scoring and call-rewrite path as `_3.c`.
- **Risks/study notes:** Largely redundancy coverage; useful when auditing stability across similar score configurations.
