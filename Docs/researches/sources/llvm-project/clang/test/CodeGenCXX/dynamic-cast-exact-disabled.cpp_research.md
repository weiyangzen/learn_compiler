# Research: sources/llvm-project/clang/test/CodeGenCXX/dynamic-cast-exact-disabled.cpp

Source group: `group-005786-b89c537bfddc`
Grouped report: `Docs/researches/groups/group-005786-b89c537bfddc_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/dynamic-cast-exact-disabled.cpp`

- Purpose: verifies when Clang must *not* use exact-vtable fast paths for `dynamic_cast`, even at `-O1`.
- Important symbols/config: two `exact` overloads casting from `A*` to `B final*` and from `C*` to `D final*`; `INEXACT` runs use hidden visibility, Apple kext mode, or `-fno-assume-unique-vtables`.
- Dependencies/integration: tests gating logic for exact dynamic-cast optimization based on vtable uniqueness assumptions and visibility.
- Risks/study notes: the key distinction is not class shape alone; backend assumptions about unique vtables determine whether direct comparisons are legal.
