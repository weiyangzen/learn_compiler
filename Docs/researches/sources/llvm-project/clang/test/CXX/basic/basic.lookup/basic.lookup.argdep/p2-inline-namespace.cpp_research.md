# Research: sources/llvm-project/clang/test/CXX/basic/basic.lookup/basic.lookup.argdep/p2-inline-namespace.cpp

Source group: `group-005089-49075b1311fd`
Grouped report: `Docs/researches/groups/group-005089-49075b1311fd_research.md`

## `sources/llvm-project/clang/test/CXX/basic/basic.lookup/basic.lookup.argdep/p2-inline-namespace.cpp`
Purpose: ADL test for inline-namespace expansion rules. Important symbols: `test1::L::M::N::O::S` and `test2::L::S` with `f1`..`f4`. Dependencies/integration: lookup must include enclosing namespaces of inline namespaces and inline children of associated namespaces. Risks/study notes: contrasts “type declared inside inline namespace chain” with “type declared in enclosing namespace containing inline namespaces.”
