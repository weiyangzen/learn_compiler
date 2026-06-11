# Research: sources/llvm-project/clang/test/CodeGen/attr-target-x87-softfp.c

Source group: `group-005753-c2a9a2cb9504`
Grouped report: `Docs/researches/groups/group-005753-c2a9a2cb9504_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-target-x87-softfp.c`
Purpose: verifies `target("x87")` and `target("no-x87")` on x86_64, both with and without global `-msoft-float`, making sure soft-float state is preserved independently of target feature toggles. Symbols are `foo` and `bar`. Integration is target-feature plus calling-convention policy interaction; study note is that `"use-soft-float"="true"` is orthogonal to `+x87/-x87`.
