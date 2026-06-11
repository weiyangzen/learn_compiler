# Research: sources/llvm-project/clang/test/Modules/Inputs/PR20399/FirstHeader.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/PR20399/FirstHeader.h`
Header-chain regression with `SecondHeader.h`, `stl_map.h`, and `vector`; typedef `std::map<int>::iterator el` and `func()` calling `std::vector<int>::func()`. Role is lazy deserialization chain fixture. Risk/study: unusual STL stubs are deliberate.
