# Research: sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-fixits-pre-increment.cpp

Source group: `group-006084-f5455fd44930`
Grouped report: `Docs/researches/groups/group-006084-f5455fd44930_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-fixits-pre-increment.cpp`
Purpose: tests rewrite of pre-incremented pointers to `(p = p.subspan(1)).data()` in value, cast, condition, arithmetic, and call-argument contexts. It also marks unsupported cases like post-increment or incrementing pointers stored in arrays. Integration role is preserving expression value while converting mutation semantics to span slicing. Study note: the target triple is fixed to `arm-apple`, likely to stabilize textual diagnostics/source ranges.
