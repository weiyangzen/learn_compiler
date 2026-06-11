# Research: sources/llvm-project/clang/test/SemaCXX/std-align-val-t-in-operator-new.cpp

Source group: `group-006077-94f2e26d315d`
Grouped report: `Docs/researches/groups/group-006077-94f2e26d315d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/std-align-val-t-in-operator-new.cpp`
Purpose: validates parsing/overload resolution for `std::align_val_t` in `operator new` and allocation expressions across standard modes and `-faligned-allocation`. Important symbols: local `std::align_val_t`, aligned types `A` and `S`, custom operators `#1`..`#3`, and bad calls like `new (123) X`. Dependencies/integration: interacts with `__STDCPP_DEFAULT_NEW_ALIGNMENT__`, aligned-new feature macro, and `alloc_align` attribute; checks power-of-two warnings and overload notes. Risks/study notes: useful for understanding when placement syntax is interpreted as aligned allocation versus ordinary placement arguments.
