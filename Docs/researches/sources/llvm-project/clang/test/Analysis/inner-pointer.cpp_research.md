# Research: sources/llvm-project/clang/test/Analysis/inner-pointer.cpp

Source group: `group-005041-5a5a3e3c43a4`
Grouped report: `Docs/researches/groups/group-005041-5a5a3e3c43a4_research.md`

## `sources/llvm-project/clang/test/Analysis/inner-pointer.cpp`
Purpose: comprehensive test suite for `cplusplus.InnerPointer`, modeling dangling inner-buffer pointers from `std::string`-family containers after destruction or reallocation. Important symbols include many `deref_after_*` functions, helper overloads `consume`, wrapper struct `S`, and external STL-like APIs such as `std::func_ref`, `default_arg`, `std::data`, `addressof`, and `__addressof`; the file covers `string`, `wstring`, `u16string`, `u32string`, mutation APIs, member wrappers, function pointers, default args, and bad returns. Dependencies are `system-header-simulator-cxx.h` plus warnings suppressed for core language dangling checks so analyzer output is isolated. Risks/study notes: the checker assumes certain library calls reallocate buffers; false positives/negatives will cluster around modeled mutation APIs and alias escape patterns.
