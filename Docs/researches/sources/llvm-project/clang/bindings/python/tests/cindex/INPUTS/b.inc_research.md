# Research: sources/llvm-project/clang/bindings/python/tests/cindex/INPUTS/b.inc

Source group: `group-004759-36a8b289af76`
Grouped report: `Docs/researches/groups/group-004759-36a8b289af76_research.md`

## `sources/llvm-project/clang/bindings/python/tests/cindex/INPUTS/b.inc`
Purpose: duplicate numeric include fixture parallel to `a.inc`. Integration role: lets tests distinguish identical contents coming from different physical include files. Risks/study notes: equality tests rely on file identity rather than textual content.
