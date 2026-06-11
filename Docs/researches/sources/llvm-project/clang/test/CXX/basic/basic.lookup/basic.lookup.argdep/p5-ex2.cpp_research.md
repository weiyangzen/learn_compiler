# Research: sources/llvm-project/clang/test/CXX/basic/basic.lookup/basic.lookup.argdep/p5-ex2.cpp

Source group: `group-005089-49075b1311fd`
Grouped report: `Docs/researches/groups/group-005089-49075b1311fd_research.md`

## `sources/llvm-project/clang/test/CXX/basic/basic.lookup/basic.lookup.argdep/p5-ex2.cpp`
Purpose: module-sensitive ADL example where associated namespaces exist in imported modules but visibility/reachability still constrains candidate selection. Important symbols: modules `M`, `N`, `Q`, namespace `R::X`, `S::f`, template `apply`, local `S::Z`. Dependencies/integration: ADL across modules, template instantiation context, and internal-linkage rejection. Risks/study notes: good example that “associated namespace” is not enough if the declaration is from the wrong module or has internal linkage.
