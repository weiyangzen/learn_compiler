# Research: sources/llvm-project/clang/test/Headers/cxx11.cpp

Source group: `group-005825-171d2fe05841`
Grouped report: `Docs/researches/groups/group-005825-171d2fe05841_research.md`

## `sources/llvm-project/clang/test/Headers/cxx11.cpp`
- Purpose: C++11 conformance test for C headers in freestanding/modules mode.
- Notes: Ensures `<stdalign.h>` does not define `alignas/alignof` macros in C++, but still sets `__alignas_is_defined`/`__alignof_is_defined`; also checks `<stdint.h>` provides `SIZE_MAX`.
