# Research: sources/llvm-project/clang/test/SemaOpenACC/combined-construct-present-clause.c

Source group: `group-006087-918c5576f2c6`
Grouped report: `Docs/researches/groups/group-006087-918c5576f2c6_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/combined-construct-present-clause.c`
Purpose: C semantic validation for `present` operands on combined loops. Important symbols/config: accepts locals, pointers, arrays, composites, and array sections; rejects arbitrary expressions, uninferable pointer sections, out-of-range sections, and plain `loop` use. Dependencies/integration: exercises shared data-clause variable-reference logic under the `present` spelling. Risks/study notes: compare with `no_create` to see that the semantic surface is intentionally almost identical except for clause name/appertainment.
