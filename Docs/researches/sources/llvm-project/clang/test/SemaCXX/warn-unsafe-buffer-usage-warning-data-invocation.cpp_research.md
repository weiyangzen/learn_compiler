# Research: sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-warning-data-invocation.cpp

Source group: `group-006085-b95e6bbab439`
Grouped report: `Docs/researches/groups/group-006085-b95e6bbab439_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-warning-data-invocation.cpp`
System-header-suppressed test for warning on unsafe `.data()` invocation when the result is cast to a larger/incompatible type or used in dynamic downcasts. It defines minimal `std::span`, `vector`, `array`, and a duplicate `data()`-bearing class to separate targeted patterns from unrelated ones. Risks/study notes are explicit TODOs for false negatives and currently conservative cast-size logic.
