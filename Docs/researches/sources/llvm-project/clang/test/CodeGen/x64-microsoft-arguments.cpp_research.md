# Research: sources/llvm-project/clang/test/CodeGen/x64-microsoft-arguments.cpp

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGen/x64-microsoft-arguments.cpp`
MS x64 ABI regression for passing/returning non-trivially-copyable or reference-containing aggregates directly/indirectly. Key structs `S1`–`S6` exercise references, nested references, deleted/defaulted assignment operators; integration role is C++ record classification for Microsoft ABI, with study value in seeing that “reference member” forces indirect return even for tiny records.
