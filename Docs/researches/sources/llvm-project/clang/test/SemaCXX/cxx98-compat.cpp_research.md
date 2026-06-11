# Research: sources/llvm-project/clang/test/SemaCXX/cxx98-compat.cpp

Source group: `group-006070-e3f876172867`
Grouped report: `Docs/researches/groups/group-006070-e3f876172867_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx98-compat.cpp`
- Purpose: broad non-pedantic compatibility test for C++11/14/17/20 features against C++98.
- Important symbols: huge catalog including `decltype`, variadics, `alignas`, attributes, Unicode/raw literals, lambdas, initializer lists, deleted/defaulted functions, rvalue refs, trailing returns, range-for, `constexpr`, `nullptr`, delegating/inheriting ctors, alias templates, variable templates, CTAD, and many edge diagnostics.
- Dependencies/configuration: runs in C++11/14/17/20 with feature macros selecting expectation differences.
- Integration role: core regression file for `-Wc++98-compat` coverage breadth.
- Risks/study notes: the file intentionally mixes compatibility warnings with real semantic errors; reading by feature cluster is easier than linearly.
