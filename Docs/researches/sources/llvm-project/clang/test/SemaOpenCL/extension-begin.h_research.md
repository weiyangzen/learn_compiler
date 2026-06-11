# Research: sources/llvm-project/clang/test/SemaOpenCL/extension-begin.h

Source group: `group-006091-703b86465d1d`
Grouped report: `Docs/researches/groups/group-006091-703b86465d1d_research.md`

## `sources/llvm-project/clang/test/SemaOpenCL/extension-begin.h`
Purpose: small OpenCL header fixture for extension pragma parsing and inclusion tests. Important symbols/config: `#pragma OPENCL EXTENSION ... : begin/end`, `struct A`, `TypedefOfA`, `PointerOfA`, overloadable `g(long)`/`g(void)`, macro `my_ext`. Dependencies: OpenCL language mode and pragma parser. Integration role: acts as reusable include input for tests that need extension-state transitions and surviving declarations across those transitions. Risks: intentionally includes duplicate `end` and macro shadowing of `my_ext`, so consumers must expect odd-but-legal surface syntax. Study notes: there is no `RUN` line here because it is an input header, not a standalone test.
