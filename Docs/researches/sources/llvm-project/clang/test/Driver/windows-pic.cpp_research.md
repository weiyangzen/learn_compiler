# Research: sources/llvm-project/clang/test/Driver/windows-pic.cpp

Source group: `group-005820-c027e19d7699`
Grouped report: `Docs/researches/groups/group-005820-c027e19d7699_research.md`

## `sources/llvm-project/clang/test/Driver/windows-pic.cpp`
Negative suite for `-fPIC` / `-fpic` / `-fPIE` / `-fpie` on Windows and Windows-itanium targets, plus confirmation that explicit `-fno-pic` / `-fno-pie` can cancel them. Integration role is target-level rejection of ELF-style relocation modes.
