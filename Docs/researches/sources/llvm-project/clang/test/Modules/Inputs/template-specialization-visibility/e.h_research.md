# Research: sources/llvm-project/clang/test/Modules/Inputs/template-specialization-visibility/e.h

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/template-specialization-visibility/e.h`
Purpose: includes `c.h` and explicitly instantiates `S<char>` and `T<char>`. Role: forces template instantiation visibility / debug-info reachability. Risk: explicit instantiation depends on full definitions.
