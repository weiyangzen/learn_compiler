# Research: sources/llvm-project/clang/test/SemaOpenACC/combined-construct-private-clause.c

Source group: `group-006087-918c5576f2c6`
Grouped report: `Docs/researches/groups/group-006087-918c5576f2c6_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/combined-construct-private-clause.c`
Purpose: C semantic coverage for `private` on combined loops, including full variable-reference grammar and sub-array behavior. Important symbols/config: globals, locals, params, composites, array sections/elements, duplicate mentions, and invalid arbitrary expressions/sub-array inference failures. Dependencies/integration: exercises generic private-list handling across `parallel/serial/kernels loop` with richer accepted forms than `deviceptr`/`attach`. Risks/study notes: one of the broader clause tests; good baseline for which object forms OpenACC treats as privatizable.
