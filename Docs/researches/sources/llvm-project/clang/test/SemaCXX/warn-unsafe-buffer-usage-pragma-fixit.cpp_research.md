# Research: sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-pragma-fixit.cpp

Source group: `group-006085-b95e6bbab439`
Grouped report: `Docs/researches/groups/group-006085-b95e6bbab439_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-pragma-fixit.cpp`
Checks that `#pragma clang unsafe_buffer_usage begin/end` suppresses fixits for accesses inside the opt-out region, even when ordinary diagnostics are otherwise enabled or combined with `#pragma clang diagnostic`. It also tests variable-group suppression propagation: if the only unsafe use in a dependency group is suppressed, the whole group should stay unfixed. Risk is subtle interaction between region suppression and group solving.
