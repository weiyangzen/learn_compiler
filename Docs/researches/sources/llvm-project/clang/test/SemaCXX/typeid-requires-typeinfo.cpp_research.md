# Research: sources/llvm-project/clang/test/SemaCXX/typeid-requires-typeinfo.cpp

Source group: `group-006079-b9aa16f958c5`
Grouped report: `Docs/researches/groups/group-006079-b9aa16f958c5_research.md`

## `sources/llvm-project/clang/test/SemaCXX/typeid-requires-typeinfo.cpp`
Version-sensitive diagnostic test for missing `<typeinfo>` / `import std` before using `typeid`. It runs in both C++20 and C++17 and expects different wording: C++20 mentions “include `<typeinfo>` or import std”, while C++17 only mentions the include. The body is minimal (`return typeid(A);`) because the target is diagnostic gating, not RTTI semantics. Integration role is frontend UX: enforcing library-availability requirements with standard-version-aware messaging. Risk is diagnostic churn if module/import policy changes.
