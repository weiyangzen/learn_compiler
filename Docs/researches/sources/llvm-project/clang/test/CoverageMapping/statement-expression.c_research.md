# Research: sources/llvm-project/clang/test/CoverageMapping/statement-expression.c

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/CoverageMapping/statement-expression.c`
Purpose: crash-only regression for GNU statement expressions used inside aggregate initializers where `break`/`goto` precede implicit initializers. Key symbols are `f1`, `f2`, struct `Foo`, labels, and comments referencing PR #89564; there are no `CHECK` patterns because successful compilation is the assertion. Study note: the integration point is deferred-region termination inside initializer codegen.
