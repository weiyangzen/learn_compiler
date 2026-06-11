# Research: sources/llvm-project/clang/test/InterfaceStubs/virtual.cpp

Source group: `group-005833-fc5e0dfb02f5`
Grouped report: `Docs/researches/groups/group-005833-fc5e0dfb02f5_research.md`

## `sources/llvm-project/clang/test/InterfaceStubs/virtual.cpp`
Purpose: checks visibility filtering for virtual functions across declared-only, inline-defined, and abstract classes. Important symbols: `Q`, `S`, `R`, hidden/default `func1`/`func2`, and object instances `q`, `s`. Integration: compares IFS omission rules with ELF symbols where hidden/default virtuals may still exist. Risks/study: key distinction is interface visibility, not mere codegen presence.
