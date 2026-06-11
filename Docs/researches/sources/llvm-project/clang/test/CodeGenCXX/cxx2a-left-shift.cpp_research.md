# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx2a-left-shift.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx2a-left-shift.cpp`
Purpose: verifies updated C++20 left-shift semantics and UBSan instrumentation. Important symbols are `lsh_overflow`, sanitizer flags, and `CHECK` vs `SANITIZED`; checks ensure only RHS bounds are checked and plain IR does not mark the shift `nsw/nuw`. Risk: compiler optimizations around shift flags can invalidate this if semantics are mis-modeled.
