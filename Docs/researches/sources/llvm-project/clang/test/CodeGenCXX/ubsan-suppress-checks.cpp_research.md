# Research: sources/llvm-project/clang/test/CodeGenCXX/ubsan-suppress-checks.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/ubsan-suppress-checks.cpp`
This test ensures UBSan does not redundantly instrument obviously non-null/non-misaligned operations, while still checking real `this`/cast/member accesses. It covers locals, arrays, lambdas, references, conversion operators, dynamic/reinterpret casts, and virtual calls through `A`, `B`, `Base`, `Derived`. Study note: it is mostly about suppression heuristics and “one check per access path” discipline.
