# Research: sources/llvm-project/clang/test/FixIt/typo-crash.cpp

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/FixIt/typo-crash.cpp`
Purpose: crash regression for missing template name and tricky namespace typo correction. Symbols/config: `template_id2<>`, `PR12297::A/B::T`, out-of-line `A::global`. Deps/integration: typo engine + namespace qualification recovery. Risks/study: comments note current suggestion quality is imperfect but must not crash.
