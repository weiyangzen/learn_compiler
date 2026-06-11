# Research: sources/llvm-project/clang/test/SemaOpenACC/combined-construct-no_create-clause.c

Source group: `group-006087-918c5576f2c6`
Grouped report: `Docs/researches/groups/group-006087-918c5576f2c6_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/combined-construct-no_create-clause.c`
Purpose: C semantic checks for `no_create` variable-list validation on combined loops. Important symbols/config: same operand spectrum as other data-clause tests: scalars, pointers, arrays, composites, arbitrary expressions, inferred/out-of-range array sections, and invalid plain `loop` use. Dependencies/integration: exercises generic OpenACC variable-reference parsing plus clause appertainment across `parallel/serial/kernels loop`. Risks/study notes: largely parallel to `present`/`firstprivate`; compare these files to isolate clause-specific versus shared validation.
