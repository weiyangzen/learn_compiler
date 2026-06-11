# Research: sources/llvm-project/clang/test/SemaCXX/lookup-through-linkage.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/lookup-through-linkage.cpp`
- `Purpose / integration`: Similar to the export test, but for linkage-specification transparent contexts.
- `Key points`: Nested namespaces are declared inside `extern "C++"` and inside `extern "C" { extern "C++" { ... } }`; functions use `using namespace` then qualified lookup into nested namespaces. It confirms linkage blocks do not break normal namespace lookup.
