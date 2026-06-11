# Research: sources/llvm-project/clang/test/CodeGenCXX/arm-pcs.cpp

Source group: `group-005779-f4b4783ba563`
Grouped report: `Docs/researches/groups/group-005779-f4b4783ba563_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/arm-pcs.cpp`
- Purpose: Covers ABI selection for homogeneous float aggregates and `pcs("aapcs")` / `pcs("aapcs-vfp")` on ARM.
- Key points: `S` is an HFA of four floats; `variadic` proves variadic functions always marshal with base AAPCS despite `aapcs-vfp`; `foo`, `bar`, and `baz` compare register usage under hard, softfp, and soft float ABIs. Study note: the file exists because ABI selection bugs here are subtle and target-option dependent.
