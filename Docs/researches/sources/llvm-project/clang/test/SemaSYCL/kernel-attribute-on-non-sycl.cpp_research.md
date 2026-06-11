# Research: sources/llvm-project/clang/test/SemaSYCL/kernel-attribute-on-non-sycl.cpp

Source group: `group-006091-703b86465d1d`
Grouped report: `Docs/researches/groups/group-006091-703b86465d1d_research.md`

## `sources/llvm-project/clang/test/SemaSYCL/kernel-attribute-on-non-sycl.cpp`
Purpose: checks `sycl_kernel` attribute is ignored outside SYCL device mode and accepted in device mode. Important symbols: templated `foo`/`foo1` with GNU and C++11 spellings. Dependencies: dual runs with and without `-fsycl-is-device`. Integration role: appertainment/feature-gating sanity test for the legacy kernel attribute. Risks: pure attribute-warning coverage. Study notes: this is the mode-gating companion to the stricter semantic checks in `kernel-attribute.cpp`.
