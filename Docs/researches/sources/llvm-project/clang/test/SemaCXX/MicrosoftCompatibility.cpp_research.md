# Research: sources/llvm-project/clang/test/SemaCXX/MicrosoftCompatibility.cpp

Source group: `group-006061-fedbe540761f`
Grouped report: `Docs/researches/groups/group-006061-fedbe540761f_research.md`

## `sources/llvm-project/clang/test/SemaCXX/MicrosoftCompatibility.cpp`
Broad Microsoft-compatibility regression suite for C++ mode, covering overload ranking, forward enum declarations, jump-over-initialization, deleted copy/copy-assign rules, missing `typename`, exception-spec mismatches, shadowing, function/object pointer conversions, and many MSVC-specific corners. Important integration points are `_MSC_VER`/`-fms-compatibility-version` gating and the expectation that Clang warns on extensions while still modeling MSVC behavior where intended.
