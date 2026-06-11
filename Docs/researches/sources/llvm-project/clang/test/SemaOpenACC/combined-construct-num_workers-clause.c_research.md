# Research: sources/llvm-project/clang/test/SemaOpenACC/combined-construct-num_workers-clause.c

Source group: `group-006087-918c5576f2c6`
Grouped report: `Docs/researches/groups/group-006087-918c5576f2c6_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/combined-construct-num_workers-clause.c`
Purpose: C `-verify` test for `num_workers` constraints on combined loops. Important symbols/config: clause duplication, `device_type`-scoped duplication, integer-type requirement, missing-expression parsing, and rejection of multi-argument forms. Dependencies/integration: similar validation path as `vector_length`, but with construct-specific availability and single-expression grammar. Risks/study notes: parser recovery around `num_workers(1, 2)` is explicitly tested, so syntax diagnostics are part of the contract here.
