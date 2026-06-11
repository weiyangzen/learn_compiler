# Research: sources/llvm-project/clang/test/CodeGenCXX/pass-by-value-noalias.cpp

Source group: `group-005792-b49292ce8be9`
Grouped report: `Docs/researches/groups/group-005792-b49292ce8be9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/pass-by-value-noalias.cpp`
Purpose: tests optional addition of `noalias` to indirect pass-by-value parameters for trivially copyable types. Important symbols: `Foo`, `NonTrivial`, `A`, `take` overloads, `CreateA`, `test`; checks distinguish plain trivial by-value params from non-trivial ones and show `sret` behavior on returned `A`. Dependencies/integration: ARM64 iPhoneOS target with/without `-fpass-by-value-is-noalias`. Risks/study notes: comments highlight escape/NRVO subtleties, so aliasing assumptions here are correctness-sensitive.
