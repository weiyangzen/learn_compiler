# Research: sources/llvm-project/clang/test/SemaSYCL/Inputs/vectorcall.hpp

Source group: `group-006091-703b86465d1d`
Grouped report: `Docs/researches/groups/group-006091-703b86465d1d_research.md`

## `sources/llvm-project/clang/test/SemaSYCL/Inputs/vectorcall.hpp`
Purpose: helper header for SYCL calling-convention tests. Important symbols: template trait `A<F>`, specializations for normal and `__vectorcall` member function pointers, `A_v`, struct `B`, `main()`. Dependencies: MSVC-style calling conventions. Integration role: reusable input proving host/aux-triple calling-convention distinctions survive template type matching. Risks: tiny header but ABI-sensitive. Study notes: return value distinguishes whether `decltype(&B::g)` retains `__vectorcall`.
