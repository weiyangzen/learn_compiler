# Research: sources/llvm-project/clang/test/SemaSYCL/sycl-cconv.cpp

Source group: `group-006091-703b86465d1d`
Grouped report: `Docs/researches/groups/group-006091-703b86465d1d_research.md`

## `sources/llvm-project/clang/test/SemaSYCL/sycl-cconv.cpp`
Purpose: SYCL device calling-convention and variadic-function diagnostics. Important symbols: `printf`, `foo(int, ...)`, `moo`, `g` with unsupported swift async CC, `sycl_entry_point`. Dependencies: SYCL device mode, with and without Windows aux triple. Integration role: ensures aux triple suppresses unsupported-CC warnings where appropriate, but variadic functions remain rejected in device code. Risks: diagnostics depend on both target CC support and SYCL restrictions, so cross-target behavior can be subtle. Study notes: `foo` is marked `sycl_external` yet still intentionally problematic because variadics are disallowed.
