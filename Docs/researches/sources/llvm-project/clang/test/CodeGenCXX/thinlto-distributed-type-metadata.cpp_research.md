# Research: sources/llvm-project/clang/test/CodeGenCXX/thinlto-distributed-type-metadata.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/thinlto-distributed-type-metadata.cpp`
Tests distributed ThinLTO backend handling of type tests with `-fwhole-program-vtables`. Pre-link IR should contain `llvm.public.type.test` + `llvm.assume`, while the optimized backend output must have those type tests lowered away and retain only the explicit builtin assume. This is pipeline integration coverage between Clang, ThinLTO indexing, and backend optimization.
