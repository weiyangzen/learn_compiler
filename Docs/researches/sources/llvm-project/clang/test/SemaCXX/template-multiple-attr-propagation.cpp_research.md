# Research: sources/llvm-project/clang/test/SemaCXX/template-multiple-attr-propagation.cpp

Source group: `group-006077-94f2e26d315d`
Grouped report: `Docs/researches/groups/group-006077-94f2e26d315d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/template-multiple-attr-propagation.cpp`
Purpose: ensures multiple thread-safety attributes on a member function propagate through templates. Important symbols: `Mutex`, `A::foo`, templated `A::bar`, and call site locking `mu1`/`mu2` before `bar<int>()`. Dependencies/integration: `-Wthread-safety-analysis`; validates that both `exclusive_locks_required` attributes remain effective on the instantiated template. Risks/study notes: small but directly tied to static analysis attribute propagation.
