# Research: sources/llvm-project/clang/test/SemaSYCL/sycl-kernel-entry-point-attr-kernel-name-module.cpp

Source group: `group-006091-703b86465d1d`
Grouped report: `Docs/researches/groups/group-006091-703b86465d1d_research.md`

## `sources/llvm-project/clang/test/SemaSYCL/sycl-kernel-entry-point-attr-kernel-name-module.cpp`
Purpose: cross-module conflict test for SYCL kernel-name uniqueness and declaration merging. Important config: `split-file`, module map with `M1/M2`, shared `common.h`. Important symbols: `common_test*`, `m1_test*`, `m2_test*`, `test5`..`test8`, kernel-name template `KN`. Dependencies: modules, SYCL host/device, implicit module maps. Integration role: ensures kernel-name conflict diagnostics work across module boundaries and that identical declarations merge instead of spuriously conflicting. Risks: module caching and source-location expectations can be fragile. Study notes: kernel-name uniqueness is global across separately imported module units.
