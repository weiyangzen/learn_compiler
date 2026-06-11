# Research: sources/llvm-project/clang/test/Driver/csky-cpus.c

Source group: `group-005807-45a488f6b128`
Grouped report: `Docs/researches/groups/group-005807-45a488f6b128_research.md`

## `sources/llvm-project/clang/test/Driver/csky-cpus.c`
- Purpose: checks accepted CSKY `-mcpu` names and corresponding feature sets.
- Important config: covers `ck801`, `ck801t`, `e801`, `ck802`, `ck802t`; validates `-target-cpu` plus feature flags.
- Integration role: CPU alias lowering test parallel to the `-march` suite.
- Risks/study notes: marked TODO for broader coverage, so visible scope is intentionally partial.
