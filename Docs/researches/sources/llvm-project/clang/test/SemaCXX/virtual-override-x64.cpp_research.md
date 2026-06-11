# Research: sources/llvm-project/clang/test/SemaCXX/virtual-override-x64.cpp

Source group: `group-006081-00ee8ed6f967`
Grouped report: `Docs/researches/groups/group-006081-00ee8ed6f967_research.md`

## `sources/llvm-project/clang/test/SemaCXX/virtual-override-x64.cpp`
Purpose: checks that on non-x86 targets unsupported calling-convention attributes only warn, and override matching still succeeds. Symbols are override chains `A/B/C/D` and `E/F` using `thiscall`, `cdecl`, and `stdcall`; integration role is target-dependent override compatibility handling. Study note: semantics intentionally decouple unsupported-attribute warnings from override failure on this target.
