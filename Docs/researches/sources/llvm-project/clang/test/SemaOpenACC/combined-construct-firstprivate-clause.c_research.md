# Research: sources/llvm-project/clang/test/SemaOpenACC/combined-construct-firstprivate-clause.c

Source group: `group-006087-918c5576f2c6`
Grouped report: `Docs/researches/groups/group-006087-918c5576f2c6_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/combined-construct-firstprivate-clause.c`
Purpose: C semantic coverage for `firstprivate` on combined `parallel/serial loop`, including invalid use on `kernels loop`. Important symbols/config: `Complete` aggregate, scalar/pointer/array/composite locals and params, valid array sections/member references, and invalid arbitrary expressions/range errors. Dependencies/integration: exercises variable-list validation, sub-array bounds/inference, and construct-specific clause appertainment. Risks/study notes: duplicates some generic data-clause validation logic; useful as a compact map of which operand forms Sema recognizes as OpenACC variable references.
