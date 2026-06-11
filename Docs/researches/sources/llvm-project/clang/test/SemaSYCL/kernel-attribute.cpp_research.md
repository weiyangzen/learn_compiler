# Research: sources/llvm-project/clang/test/SemaSYCL/kernel-attribute.cpp

Source group: `group-006091-703b86465d1d`
Grouped report: `Docs/researches/groups/group-006091-703b86465d1d_research.md`

## `sources/llvm-project/clang/test/SemaSYCL/kernel-attribute.cpp`
Purpose: semantic validation for `sycl_kernel` attribute usage. Important symbols: bad globals/functions, malformed templates, valid two-plus-template-parameter forms. Dependencies: `-fsycl-is-device -verify`. Integration role: locks appertainment, no-arguments rule, minimum template parameter count, first-two-parameters-kind restriction, `void` return, and single-parameter kernel functor signature. Risks: this covers the older SYCL kernel attribute rather than the newer entry-point attribute, so future deprecation could reduce relevance. Study notes: the valid form is intentionally narrow.
