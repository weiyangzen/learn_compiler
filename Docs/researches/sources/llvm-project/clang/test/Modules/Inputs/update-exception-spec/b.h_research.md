# Research: sources/llvm-project/clang/test/Modules/Inputs/update-exception-spec/b.h

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/update-exception-spec/b.h`
Purpose: repeats `A`/`B` and adds inline explicit destructor call `f(B*)`. Role: checks loaded exception spec updates into destructor lookup. Risk: duplication is deliberate.
