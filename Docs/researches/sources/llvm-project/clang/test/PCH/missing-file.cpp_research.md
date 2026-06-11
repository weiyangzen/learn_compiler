# Research: sources/llvm-project/clang/test/PCH/missing-file.cpp

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/missing-file.cpp`
Purpose: validates that Clang can read a PCH after the original header is deleted and still emit a sensible diagnostic when later source lookup is needed. It depends on a generated `%t.h` containing `S`, `foo`, and `tf<T>`; the TU optionally triggers redeclaration or template instantiation paths via `REDECL` / `INSTANTIATION`. Risk is crashing or emitting unusable locations when original source files are unavailable.
