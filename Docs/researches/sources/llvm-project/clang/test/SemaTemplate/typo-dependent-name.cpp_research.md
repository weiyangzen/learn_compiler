# Research: sources/llvm-project/clang/test/SemaTemplate/typo-dependent-name.cpp

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/typo-dependent-name.cpp`
Purpose: typo-correction regression around dependent names that syntactically resemble template-ids. `X` shows a dependent `inner` name that cannot be typo-corrected eagerly; `Y` shows a non-existent member that can be corrected to `Inner`. Study note: the main risk is over-eager typo correction changing parse meaning in dependent contexts.
