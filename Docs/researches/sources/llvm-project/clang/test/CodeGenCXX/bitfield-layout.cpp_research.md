# Research: sources/llvm-project/clang/test/CodeGenCXX/bitfield-layout.cpp

Source group: `group-005781-cd8444ecdb84`
Grouped report: `Docs/researches/groups/group-005781-cd8444ecdb84_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/bitfield-layout.cpp`
Mixes layout checks and executable semantics for unusual bitfield widths in unions/locals, including over-wide fields (`int b:39`, `unsigned long long b:65`) and signed truncation behavior. Important symbols are `Test1`–`Test4`, `test_assign`, `test_init`, and the `extern "C"` truncation tests that ensure constant folding returns expected signed values like `-1` or `3917`. Integration role is ABI/layout plus semantic truncation of bitfield initialization/reads; risk area is target-width sensitivity, especially LP64-specific union layouts.
