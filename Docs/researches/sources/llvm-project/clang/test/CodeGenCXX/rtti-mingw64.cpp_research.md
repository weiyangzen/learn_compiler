# Research: sources/llvm-project/clang/test/CodeGenCXX/rtti-mingw64.cpp

Source group: `group-005794-ac6c95118eb8`
Grouped report: `Docs/researches/groups/group-005794-ac6c95118eb8_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/rtti-mingw64.cpp`
MinGW/Cygwin-specific RTTI test, especially for virtual inheritance metadata on `_ZTI1B`, where the base offset/flags field must be `i64`. This is narrow but ABI-critical because a wrong field width silently breaks cross-toolchain compatibility.
