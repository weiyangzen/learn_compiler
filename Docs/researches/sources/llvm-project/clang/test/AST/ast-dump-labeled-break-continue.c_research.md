# Research: sources/llvm-project/clang/test/AST/ast-dump-labeled-break-continue.c

Source group: `group-005017-87b6d30f72cd`
Grouped report: `Docs/researches/groups/group-005017-87b6d30f72cd_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-labeled-break-continue.c`
- Purpose: C2y AST-dump test for labeled `break` and `continue`.
- Important symbols/configuration: under `-std=c2y`, `TestLabeledBreakContinue` defines labels `a` and `c` around `while`/`for` loops and checks that `BreakStmt`/`ContinueStmt` print both the label name and resolved target statement kind.
- Integration/risk/study notes: this is new-language-surface coverage for control-flow ASTs, including PCH round-tripping. Risk is parser/AST target binding for labeled loop-control statements.
