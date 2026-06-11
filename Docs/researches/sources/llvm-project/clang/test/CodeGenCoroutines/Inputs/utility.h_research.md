# Research: sources/llvm-project/clang/test/CodeGenCoroutines/Inputs/utility.h

Source group: `group-005797-331e8e652085`
Grouped report: `Docs/researches/groups/group-005797-331e8e652085_research.md`

## `sources/llvm-project/clang/test/CodeGenCoroutines/Inputs/utility.h`
Purpose: tiny mock `<utility>` providing `remove_reference` and `std::move`. Important symbols are the primary/specialized `remove_reference` templates and `move`. Dependencies are none beyond templates and casts. Study note: this exists to keep coroutine tests hermetic and standard-library-independent.
