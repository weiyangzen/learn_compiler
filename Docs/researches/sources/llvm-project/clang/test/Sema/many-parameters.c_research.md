# Research: sources/llvm-project/clang/test/Sema/many-parameters.c

Source group: `group-006055-c05e045d60a9`
Grouped report: `Docs/researches/groups/group-006055-c05e045d60a9_research.md`

## `sources/llvm-project/clang/test/Sema/many-parameters.c`
- Purpose: regression for handling functions with at least 256 parameters, crossing the `ParmVarDecl` fast-path/slow-path boundary noted in the comment.
- Key symbols: declaration of `foo` with `x0` through `x299`; `RUN:` uses `-std=c99`.
- Integration/risk/study: crash-only test tied to AST storage strategy; diagnostics are irrelevant here, so implementation refactors must still preserve non-crashing behavior.
