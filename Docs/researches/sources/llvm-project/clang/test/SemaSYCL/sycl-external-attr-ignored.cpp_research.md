# Research: sources/llvm-project/clang/test/SemaSYCL/sycl-external-attr-ignored.cpp

Source group: `group-006091-703b86465d1d`
Grouped report: `Docs/researches/groups/group-006091-703b86465d1d_research.md`

## `sources/llvm-project/clang/test/SemaSYCL/sycl-external-attr-ignored.cpp`
Purpose: verifies `sycl_external` is ignored with warnings when SYCL is not enabled. Important symbols: `bar`, variable `a`, template `ft`. Dependencies: plain `-fsyntax-only -verify`. Integration role: feature-gating test preventing the attribute from affecting non-SYCL builds. Risks: none beyond warning wording. Study notes: includes explicit template instantiation to show ignored attributes do not interfere with templates.
