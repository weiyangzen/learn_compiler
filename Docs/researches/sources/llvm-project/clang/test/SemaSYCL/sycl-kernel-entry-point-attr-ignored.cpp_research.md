# Research: sources/llvm-project/clang/test/SemaSYCL/sycl-kernel-entry-point-attr-ignored.cpp

Source group: `group-006091-703b86465d1d`
Grouped report: `Docs/researches/groups/group-006091-703b86465d1d_research.md`

## `sources/llvm-project/clang/test/SemaSYCL/sycl-kernel-entry-point-attr-ignored.cpp`
Purpose: confirms the attribute is ignored when SYCL support is absent. Important symbols: `KN`, `ok1`, templated `ok2`. Dependencies: plain host compilation without SYCL. Integration role: feature-gating/warning behavior only. Risks: minimal. Study notes: mirrors the ignored-attribute tests for `sycl_external`.
