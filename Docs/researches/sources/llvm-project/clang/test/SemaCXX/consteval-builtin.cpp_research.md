# Research: sources/llvm-project/clang/test/SemaCXX/consteval-builtin.cpp

Source group: `group-006066-43c005c6636d`
Grouped report: `Docs/researches/groups/group-006066-43c005c6636d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/consteval-builtin.cpp`
Purpose: tests feature detection and immediate-function semantics for `__builtin_is_within_lifetime` across C, C++98, C++11-17, and C++20+. Important symbols are the `__has_builtin` / `__has_constexpr_builtin` probes, template `f1`, and `f2`-`f4`, which cover address-taking, `if consteval`, direct-call requirements, and non-constexpr arguments. Integration role is builtin exposure + consteval classification; main risks are standard-gated availability and ensuring constexpr-call sites become immediate functions only in the supported modes.
