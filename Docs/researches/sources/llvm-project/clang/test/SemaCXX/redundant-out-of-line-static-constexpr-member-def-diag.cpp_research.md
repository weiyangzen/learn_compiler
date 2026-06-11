# Research: sources/llvm-project/clang/test/SemaCXX/redundant-out-of-line-static-constexpr-member-def-diag.cpp

Source group: `group-006076-001b9188e3a2`
Grouped report: `Docs/researches/groups/group-006076-001b9188e3a2_research.md`

## `sources/llvm-project/clang/test/SemaCXX/redundant-out-of-line-static-constexpr-member-def-diag.cpp`
C++17 diagnostic test for redundant out-of-line definitions of `constexpr` static data members. `A::n` and `A::m` deliberately use two spelling forms (`constexpr int` and `const int`) to ensure both warn under the deprecated redundant-definition rule. Integration role is standard-version-sensitive deprecation diagnostics; study note is that warning policy is validated even under `-Werror` with selective downgrade.
