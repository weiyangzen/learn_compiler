# Research: sources/llvm-project/clang/test/Analysis/retain-release-cpp-classes.cpp

Source group: `group-005045-4f4465489b93`
Grouped report: `Docs/researches/groups/group-005045-4f4465489b93_research.md`

## `sources/llvm-project/clang/test/Analysis/retain-release-cpp-classes.cpp`
Purpose: no-diagnostics regression for retain/release modeling through C++ object fields. It ensures a retained CF object reachable through object graphs is not reported leaked merely because the original path is invalidated.

Important symbols/configuration: `S1::returnFieldAtPlus0()` returns a stored `CFTypeRef`; `foo` invalidates `s1`, stores it in `S2`, then retains `s1->returnFieldAtPlus0()`. The comment explains that the retained pointer remains reachable via `s1`/`s2`, so there must be no end-of-path leak note.

Dependencies/integration role: depends on `core` and `osx` retain/release modeling with text output. It exercises symbolic reachability across C++ aggregates under invalidation.

Risks/study notes: the `FIXME` notes a remaining missing warning after `invalidate(&s2)`, where the per-function retain/release contract should arguably be enforced. So this file documents both current suppression behavior and a known blind spot.
