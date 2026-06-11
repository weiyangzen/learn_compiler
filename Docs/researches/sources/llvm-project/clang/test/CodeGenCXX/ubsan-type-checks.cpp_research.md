# Research: sources/llvm-project/clang/test/CodeGenCXX/ubsan-type-checks.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/ubsan-type-checks.cpp`
Purpose: baseline type-check sanitizer coverage for `alignment`, `null`, `object-size`, and `vptr`. `A::do_nothing` vs `B::do_nothing` separate empty/non-empty object checks; `invalid_cast` and `invalid_cast2` verify how null checking combines with vptr cache-miss instrumentation. Integration role is core sanitizer plumbing for member access and bad polymorphic casts.
