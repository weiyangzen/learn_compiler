# Research: sources/llvm-project/clang/test/SemaCXX/warn-dangling-local.cpp

Source group: `group-006081-00ee8ed6f967`
Grouped report: `Docs/researches/groups/group-006081-00ee8ed6f967_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-dangling-local.cpp`
Purpose: checks `-Wdangling-assignment-gsl` for locals assigned pointers/references into temporaries, including array temporaries, cast-heavy lifetime issues, and `std::basic_string().c_str()` owner modeling. Important symbols are `f()`, `g()`, local `std::basic_string`, and `test`. Integration role: local lifetime diagnostics with GSL-owner knowledge. Study note: comments document current false-negative/wording limitations.
