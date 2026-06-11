# Research: sources/llvm-project/clang/test/SemaCXX/template-specialization-fatal.cpp

Source group: `group-006077-94f2e26d315d`
Grouped report: `Docs/researches/groups/group-006077-94f2e26d315d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/template-specialization-fatal.cpp`
Purpose: regression that a fatal include error does not trigger an assertion during later template specialization processing. Important symbols: missing include `"not_found.h"` and partial specialization of `foo` using a complex `decltype`. Dependencies/integration: only verifies graceful failure after an earlier fatal diagnostic. Risks/study notes: crash-resistance test; semantic details of `foo` are secondary.
