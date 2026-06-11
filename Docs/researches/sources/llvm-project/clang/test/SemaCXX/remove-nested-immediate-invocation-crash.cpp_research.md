# Research: sources/llvm-project/clang/test/SemaCXX/remove-nested-immediate-invocation-crash.cpp

Source group: `group-006076-001b9188e3a2`
Grouped report: `Docs/researches/groups/group-006076-001b9188e3a2_research.md`

## `sources/llvm-project/clang/test/SemaCXX/remove-nested-immediate-invocation-crash.cpp`
Deliberately malformed reduced testcase for a crash in nested immediate-invocation cleanup under GNU C++20. There are no stable semantic symbols beyond the broken template/alias fragments; the value is entirely in parser/semantic recovery through a sequence of syntax errors. Integration role is crash prevention after invalid consteval/immediate-invocation constructs.
