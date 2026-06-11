# Research: sources/llvm-project/clang/test/Analysis/NewDelete-sized-deallocation.cpp

Source group: `group-005035-233998162bcf`
Grouped report: `Docs/researches/groups/group-005035-233998162bcf_research.md`

## `sources/llvm-project/clang/test/Analysis/NewDelete-sized-deallocation.cpp`
Regression for sized deallocation support, especially under `-fsized-deallocation` and with/without included system-header declarations. `leak()` should still leak, but `no_leak()` must not be misdiagnosed just because a sized `operator delete` exists. The test matrix also covers C++11/14/17 and inline allocator definitions.
