# Research: sources/llvm-project/clang/test/Parser/pragma-fp.cpp

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/pragma-fp.cpp`
- Purpose: parser diagnostics for `#pragma clang fp` option syntax.
- Key details: covers missing option, invalid option names, missing/invalid parens and arguments, extra trailing tokens, placement inside a loop body, invalid `exceptions(on)`, and one valid compound pragma with multiple options.
- Integration/risk/study notes: concise reference for accepted `contract`, `reassociate`, `reciprocal`, and `exceptions` subgrammar.
