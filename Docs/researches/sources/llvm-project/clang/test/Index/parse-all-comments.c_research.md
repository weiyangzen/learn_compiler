# Research: sources/llvm-project/clang/test/Index/parse-all-comments.c

Source group: `group-005831-0993c43c1d7e`
Grouped report: `Docs/researches/groups/group-005831-0993c43c1d7e_research.md`

## `sources/llvm-project/clang/test/Index/parse-all-comments.c`
Purpose: regression suite for `-fparse-all-comments`, distinguishing ordinary comments, Doxygen comments, trailing/leading comment merging, and behavior through direct parse vs PCH reload. The code payload is a catalog of comment placement patterns around declarations.

Important symbols/configuration: the `HEADER` guard split, many `notdoxy*` / `trdoxy*` declarations, PCH generation via `c-index-test -write-pch`, direct parse with XML schema validation, and mirrored checks against PCH-loaded output. Dependencies are Clang raw-comment parsing, comment-to-decl attachment rules, PCH serialization, and `FileCheck`. Risks are high check brittleness and sensitivity to any changes in comment-merging heuristics.

Study notes: several `CHECK-NOT` assertions are as important as the positive checks; this file documents edge cases where comments must not migrate to adjacent declarations.
