# Research: sources/llvm-project/clang/test/SemaCXX/member-pointers-2.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/member-pointers-2.cpp`
- `Purpose / integration`: IR-only regression ensuring expressions like `&Test0::memfoo++` are built as proper member-access expressions, not raw declarations.
- `Key points`: `Test0::test` forms addresses from post-inc/dec, array elements, `->` through member pointers, nested struct fields, and member-function-call results. The `rdar9065289` namespace adds function-pointer data member invocation via `->*`.
