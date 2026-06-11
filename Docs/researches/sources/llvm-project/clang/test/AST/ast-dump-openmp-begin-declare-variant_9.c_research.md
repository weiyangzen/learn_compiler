# Research: sources/llvm-project/clang/test/AST/ast-dump-openmp-begin-declare-variant_9.c

Source group: `group-005018-3e5835c8c185`
Grouped report: `Docs/researches/groups/group-005018-3e5835c8c185_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-begin-declare-variant_9.c`
- **Purpose:** Tests interaction between variant-enabled functions and function-pointer materialization, array storage, comma expressions, and indirect calls.
- **Important symbols/config:** `typedef int(*fd)(void);`, array `fns[2]`, assignments `&also_before` and `also_after`, then calls through `(foo(), also_after)()`, `(fns[0])()`, and `(1[fns])()`. Direct assignments capture base function pointers, while the comma-expression call uses direct function semantics.
- **Dependencies/integration:** Depends on distinguishing direct named calls from indirect pointer calls; variant dispatch should not rewrite arbitrary function-pointer invocations.
- **Risks/study notes:** Important semantic boundary test. Once a base function decays to a pointer and is stored, later indirect calls operate on that pointer, not on a re-selected variant.
