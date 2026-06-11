# Research: sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-no-fixits.cpp

Source group: `group-006085-b95e6bbab439`
Grouped report: `Docs/researches/groups/group-006085-b95e6bbab439_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-no-fixits.cpp`
Ensures `-fsafe-buffer-usage-suggestions` produces no parseable fixits in unsupported language modes and standards: C, older C++, and ObjC++. The body still uses ordinary unsafe pointer patterns and typedef aliases, but the only checked output is `CHECK-NOT: fix-it:`. Integration role is option/language gating for the fixer.
