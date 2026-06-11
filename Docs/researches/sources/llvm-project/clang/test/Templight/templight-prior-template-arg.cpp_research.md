# Research: sources/llvm-project/clang/test/Templight/templight-prior-template-arg.cpp

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/Templight/templight-prior-template-arg.cpp`
Purpose: checks Templight events for template-template parameter substitution and partial-ordering work. `B<A> b` should emit `PriorTemplateArgumentSubstitution`, `PartialOrderingTTP`, normal instantiation, and memoization. Study note: this file specifically covers template-template argument handling rather than type/non-type arguments.
