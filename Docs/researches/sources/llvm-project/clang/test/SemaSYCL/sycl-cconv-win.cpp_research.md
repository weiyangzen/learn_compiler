# Research: sources/llvm-project/clang/test/SemaSYCL/sycl-cconv-win.cpp

Source group: `group-006091-703b86465d1d`
Grouped report: `Docs/researches/groups/group-006091-703b86465d1d_research.md`

## `sources/llvm-project/clang/test/SemaSYCL/sycl-cconv-win.cpp`
Purpose: verifies Windows host calling conventions survive SYCL device compilation when using an AMDGPU device triple and Windows aux triple. Important symbols: includes helper `vectorcall.hpp`. Dependencies: `-aux-triple x86_64-pc-windows-msvc -fsycl-is-device`. Integration role: ABI compatibility smoke test for member-function-pointer type matching under aux-triple rules. Risks: all behavior delegated to the included helper. Study notes: no diagnostics expected means the trait specializations still discriminate correctly.
