# Research: sources/llvm-project/clang/test/SemaCXX/designated-initializers.cpp

Source group: `group-006071-97f307cbe60b`
Grouped report: `Docs/researches/groups/group-006071-97f307cbe60b_research.md`

## `sources/llvm-project/clang/test/SemaCXX/designated-initializers.cpp`
Purpose: broader designated-initializer test covering template instantiations, override warnings, reordering, references, nested designators, hole filling, ADL, and large array designators. Important symbols include `Foo/Bar`, `Reorder*`, `NoCheckingFilledHoles::X/Y`, `LargeArrayDesignator`, and `ADL::X::g`; config enables both `-Winitializer-overrides` and alias `-Woverride-init`. Integration role: exercises initializer-list semantic bookkeeping and warning emission; risk is high around ordering, default initialization of skipped fields, and nested designator paths.
