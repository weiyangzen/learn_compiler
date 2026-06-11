# Research: sources/llvm-project/clang/test/SemaSYCL/sycl-kernel-entry-point-attr-kernel-name-pch.cpp

Source group: `group-006091-703b86465d1d`
Grouped report: `Docs/researches/groups/group-006091-703b86465d1d_research.md`

## `sources/llvm-project/clang/test/SemaSYCL/sycl-kernel-entry-point-attr-kernel-name-pch.cpp`
Purpose: same kernel-name conflict coverage across PCH boundaries. Important config: split PCH header/test source and separate host/device PCH builds. Important symbols: `pch_test1`, `pch_test2`, `test1`, `test2`, `KN`. Dependencies: PCH infrastructure. Integration role: confirms serialized declarations still participate in global kernel-name conflict checking. Risks: PCH source-location stability matters for expected notes. Study notes: minimal but important persistence test for attribute metadata.
