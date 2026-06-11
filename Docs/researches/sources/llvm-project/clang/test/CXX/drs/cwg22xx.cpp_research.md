# Research: sources/llvm-project/clang/test/CXX/drs/cwg22xx.cpp

Source group: `group-005094-4df97a408e6c`
Grouped report: `Docs/researches/groups/group-005094-4df97a408e6c_research.md`

## `sources/llvm-project/clang/test/CXX/drs/cwg22xx.cpp`
Purpose: grouped DR test for 2200-series issues, especially modern template, lambda, and structured binding rules. Important symbols/config: lambda shadowing (`cwg2211`), bit-field qualifiers (`cwg2229`), parameter packs/default arguments (`cwg2233`), explicit constructors with reference binding (`cwg2267`), inherited constructors and overload ambiguity (`cwg2277`), structured binding self-reference (`cwg2285`), and template destructor syntax (`cwg2292`). Dependencies/integration: pure `-verify`, mostly C++11+ and C++17+ features. Risks/study notes: `cwg2233` has known specialization limitations noted in comments; this file is a compact map of parser-plus-overload corner cases introduced by modern syntax.
