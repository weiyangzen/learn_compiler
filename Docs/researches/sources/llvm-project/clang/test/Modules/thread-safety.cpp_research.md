# Research: sources/llvm-project/clang/test/Modules/thread-safety.cpp

Source group: `group-005841-138995ee7dca`
Grouped report: `Docs/researches/groups/group-005841-138995ee7dca_research.md`

## `sources/llvm-project/clang/test/Modules/thread-safety.cpp`
- Purpose: regression test ensuring thread-safety analysis works correctly when lock annotations and helper APIs come from imported modules.
- Important symbols/configuration: `X::f()` manipulates `m.lock()`, `m.unlock()`, and `unlock(*this)` under `-Wthread-safety`.
- Dependencies/integration: includes `b.h` and `c.h` from `Inputs/thread-safety`; expected-no-diagnostics means imported annotations and modeled effects are preserved.
- Risks/study notes: if module deserialization drops capability/lock metadata, this kind of test starts emitting false positives.
