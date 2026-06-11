# Research: sources/llvm-project/clang/test/SemaCXX/eval-crashes.cpp

Source group: `group-006072-c8e5acb67a61`
Grouped report: `Docs/researches/groups/group-006072-c8e5acb67a61_research.md`

## `sources/llvm-project/clang/test/SemaCXX/eval-crashes.cpp`
- Purpose: crash-regression collection for constant evaluation / initialization edge cases in C++17-era semantics.
- Important configuration: `-std=c++1z -verify`.
- Important symbols: namespaces `pr32864_0`, `pr33140_*`, `GH67317`, `GH96670`; cases include defaulted refs, designated initializers, reference members, default args, and NTTP references.
- Dependencies/integration: exercises evaluator robustness more than specific diagnostics, across initialization, array/list formation, constexpr defaults, and template argument binding.
- Risks: many tests exist only because they once crashed; semantically small edits can accidentally stop exercising the bug path.
- Study notes: comments flag one still-disabled crash scenario in `pr33140_6`, which is useful context for outstanding evaluator limitations.
