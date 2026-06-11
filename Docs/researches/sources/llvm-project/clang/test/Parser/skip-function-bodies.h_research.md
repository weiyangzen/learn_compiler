# Research: sources/llvm-project/clang/test/Parser/skip-function-bodies.h

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/skip-function-bodies.h`
- Purpose: trivial header with one function body, likely used by other tests exercising body-skipping.
- Key details: `header1` just returns its parameter.
- Integration/risk/study notes: no standalone diagnostics here; the file’s value is as simple parseable input for skip-body machinery elsewhere.
