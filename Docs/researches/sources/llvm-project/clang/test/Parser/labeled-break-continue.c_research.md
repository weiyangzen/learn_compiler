# Research: sources/llvm-project/clang/test/Parser/labeled-break-continue.c

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/labeled-break-continue.c`
- Purpose: tests named `break`/`continue` syntax for C2y and the `-fnamed-loops` extension path.
- Key details: labels `x1`/`x2` annotate loops; “disabled” verify prefixes ensure older modes emit the right gating errors while enabled modes accept the syntax.
- Integration/risk/study notes: language-feature gate with no semantic body complexity.
