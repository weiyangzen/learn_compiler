# Research: sources/llvm-project/clang/test/SemaCXX/constexpr-return-non-void-cxx2b.cpp

Source group: `group-006066-43c005c6636d`
Grouped report: `Docs/researches/groups/group-006066-43c005c6636d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/constexpr-return-non-void-cxx2b.cpp`
Purpose: checks C++23 warning behavior when non-void `constexpr` / `consteval` functions and lambdas fall off the end. It also covers `if consteval`, switch fallthrough diagnostics, and the fact that `constinit bool l = j();` fails because `j()` has a non-constant path. Integration role is language-mode-specific diagnostic policy; risk is interplay between constexpr flow analysis and general return/fallthrough warnings.
