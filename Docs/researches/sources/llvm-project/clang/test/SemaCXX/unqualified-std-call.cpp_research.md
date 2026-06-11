# Research: sources/llvm-project/clang/test/SemaCXX/unqualified-std-call.cpp

Source group: `group-006080-1283b40a7db3`
Grouped report: `Docs/researches/groups/group-006080-1283b40a7db3_research.md`

## `sources/llvm-project/clang/test/SemaCXX/unqualified-std-call.cpp`
- Purpose: warning-only suite for unqualified `std::move` / `std::forward` usage.
- Important symbols/config: tests through `using namespace std`, named `using`, templates, ADL, inline namespace `__1`, aliases, and overload-shadowing cases.
- Dependencies/integration: requires Clang to recognize std utility calls semantically even when found unqualified, but avoid false positives when overload sets or unrelated functions are involved.
- Risks/study notes: useful when tweaking lookup-based heuristics; false positives around overloads and ADL are the main risk.
