# Research: sources/llvm-project/clang/test/SemaCXX/builtin-object-size-cxx14.cpp

Source group: `group-006064-e189ba78c6a0`
Grouped report: `Docs/researches/groups/group-006064-e189ba78c6a0_research.md`

## `sources/llvm-project/clang/test/SemaCXX/builtin-object-size-cxx14.cpp`
Purpose: verifies `__builtin_object_size` in constexpr contexts and in `enable_if`-driven overload selection. Important symbols: `bos0`..`bos3`, `copy5CharsInto`, `copy5CharsIntoStrict`, `LargeStruct`, `SmallStruct`, `InvalidBase`, `bos_new`. Dependencies/config: C++14, C++20, and C++2b runs. Integration role: checks folding for all object-size modes, interaction with array/subobject initialization, invalid base expressions, and the C++14-vs-C++20 `new` constant-expression split. Risks/study notes: relies on EvalMode distinctions between object-size kinds and on mode-specific constexpr rules.
