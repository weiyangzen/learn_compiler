# Research: sources/llvm-project/clang/test/SemaSYCL/float128.cpp

Source group: `group-006091-703b86465d1d`
Grouped report: `Docs/researches/groups/group-006091-703b86465d1d_research.md`

## `sources/llvm-project/clang/test/SemaSYCL/float128.cpp`
Purpose: enforces rejection of `__float128` in SYCL device-emitted code while allowing host parsing. Important symbols: alias `BIGTY`, template `Z<T>`, `usage`, lambda captures, function `foo`, `kernel` launcher. Dependencies: `-fsycl-is-device -verify` on `spir64`. Integration role: checks that unsupported 128-bit floating types diagnose on actual device-use/ODR-use paths, including fields, captures, calls, and expressions, while benign contexts like `sizeof` remain allowed. Risks: many notes/errors depend on call-chain diagnostics; changes in “emitted during device compilation” analysis can shift results. Study notes: this is a canonical SYCL “unsupported type reachable from device” test.
