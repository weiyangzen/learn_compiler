# Research: sources/llvm-project/clang/test/SemaSYCL/special-class-attribute-on-non-sycl.cpp

Source group: `group-006091-703b86465d1d`
Grouped report: `Docs/researches/groups/group-006091-703b86465d1d_research.md`

## `sources/llvm-project/clang/test/SemaSYCL/special-class-attribute-on-non-sycl.cpp`
Purpose: mode-gating test for `sycl_special_class` outside SYCL. Important symbols: `special_class`. Dependencies: dual runs with/without SYCL device mode. Integration role: ensures attribute is ignored in non-SYCL compilation and accepted quietly in device mode. Risks: trivial. Study notes: counterpart to the semantic validator below.
