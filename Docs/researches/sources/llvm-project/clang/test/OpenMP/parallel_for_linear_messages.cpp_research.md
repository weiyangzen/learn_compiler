# Research: sources/llvm-project/clang/test/OpenMP/parallel_for_linear_messages.cpp

Source group: `group-005895-e4df70b3fa66`
Grouped report: `Docs/researches/groups/group-005895-e4df70b3fa66_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_for_linear_messages.cpp`
Purpose: parser/semantic diagnostics for `linear(...)`, including OpenMP 5.2 `step(...)` syntax.

Important symbols/configuration: `xxx` validates uninitialized step/value warnings. `test_linear_colons` focuses on parser ambiguity around `:` versus `::`; `test_template` and `test_warn<0>` exercise type restrictions and zero-step warnings. `foomain`/`main` cover incomplete types, non-integral/non-pointer items, threadprivate exclusion, references, and OMP52 multiple-step diagnostics.

Dependencies/integration: exercises clause parser, name lookup, constant-step evaluation, and version-gated `step(...)` syntax.

Risks/study notes: colon parsing around nested names is the most subtle part. The file is useful for distinguishing grammar errors from semantic “linear variable type” failures.
