# Research: sources/llvm-project/clang/test/Analysis/malloc-std-namespace.cpp

Source group: `group-005042-8bcd702b37d3`
Grouped report: `Docs/researches/groups/group-005042-8bcd702b37d3_research.md`

## `sources/llvm-project/clang/test/Analysis/malloc-std-namespace.cpp`
- Purpose: verifies `unix.Malloc` recognizes `std::malloc` / `std::free` declarations from C++ headers.
- Key configuration: `core,unix.Malloc`, text output.
- Important symbols: `leak`, `no_leak`, `invalid_free`.
- Dependencies: simulated C++ system header with `std::malloc` and `std::free`.
- Integration role: confirms namespace-qualified libc APIs are modeled identically to global ones.
- Risks/study notes: `invalid_free` also checks path notes for freeing a local address through `std::free`.
