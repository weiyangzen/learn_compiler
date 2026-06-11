# Research: sources/llvm-project/clang/test/Modules/preferred_name_header_unit.cpp

Source group: `group-005840-918161e66a14`
Grouped report: `Docs/researches/groups/group-005840-918161e66a14_research.md`

## `sources/llvm-project/clang/test/Modules/preferred_name_header_unit.cpp`
Purpose: header-unit regression around `__preferred_name__` on `basic_string` and later use inside `std::filesystem::path`. Important symbols are `std::pmr::string`, preferred-name-marked `basic_string`, `basic_string_view`, and `path::__root_directory()`. Integration role is ensuring a separately imported header unit does not disturb preferred-name-based pretty-print/type identity.
