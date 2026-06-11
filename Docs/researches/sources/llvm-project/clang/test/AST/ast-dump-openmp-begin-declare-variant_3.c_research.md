# Research: sources/llvm-project/clang/test/AST/ast-dump-openmp-begin-declare-variant_3.c

Source group: `group-005018-3e5835c8c185`
Grouped report: `Docs/researches/groups/group-005018-3e5835c8c185_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-begin-declare-variant_3.c`
- **Purpose:** Same general scenario as `_2.c`, but with scores reversed so the llvm implementation variant becomes the preferred `also_before` specialization.
- **Important symbols/config:** `device={kind(cpu)}` variant returns `1`; `implementation={vendor(score(100):llvm)}` variant returns `0`. Base `also_before` carries both attrs; `test` should select the higher-priority implementation variant.
- **Dependencies/integration:** Depends on OpenMP trait scoring precedence, not just presence/absence of matches.
- **Risks/study notes:** Best paired with `_2.c` to study precedence rules. The AST shape stays similar while only callee binding expectations change.
