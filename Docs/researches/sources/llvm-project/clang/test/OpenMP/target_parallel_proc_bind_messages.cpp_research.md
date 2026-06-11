# Research: sources/llvm-project/clang/test/OpenMP/target_parallel_proc_bind_messages.cpp

Source group: `group-005940-43c13c4ee84b`
Grouped report: `Docs/researches/groups/group-005940-43c13c4ee84b_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_parallel_proc_bind_messages.cpp`
- Purpose: parser/semantic test for `proc_bind` on `target parallel`, including OpenMP-version-specific accepted keywords.
- Important symbols/configuration: RUN lines distinguish OpenMP 5.0 vs 5.1 verification prefixes; accepted forms are `master/close/spread` in 5.0 and `primary` added in 5.1.
- Dependencies/integration: validates clause parsing only, including duplicate-clause rejection and malformed-parenthesis handling; no codegen content.
- Risks/study notes: this is version-gated behavior, so spec wording or keyword set changes will require dual-prefix maintenance; good reference for how Clang encodes evolving OpenMP grammar in one file.
