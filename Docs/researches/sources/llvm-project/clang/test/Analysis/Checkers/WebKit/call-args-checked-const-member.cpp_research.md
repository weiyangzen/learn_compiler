# Research: sources/llvm-project/clang/test/Analysis/Checkers/WebKit/call-args-checked-const-member.cpp

Source group: `group-005033-94d3aa124d8a`
Grouped report: `Docs/researches/groups/group-005033-94d3aa124d8a_research.md`

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/call-args-checked-const-member.cpp`
WebKit `UncheckedCallArgsChecker` regression covering const/non-const `CheckedPtr`, `CheckedRef`, and `std::unique_ptr` members, including helper methods that lazily initialize const members via `const_cast`. The test distinguishes safe patterns (`ensureObj3`, `ensureObj6`) from unsafe ones (`m_obj2`, `badEnsureObj4`), so its value is in modeling whether returned references/pointers remain checked or become potentially unchecked after control flow.
