# Research: sources/llvm-project/clang/test/CodeGenCXX/aarch64-mangle-sve-vectors.cpp

Source group: `group-005778-9ea2b12e2ae0`
Grouped report: `Docs/researches/groups/group-005778-9ea2b12e2ae0_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/aarch64-mangle-sve-vectors.cpp`
Purpose: exhaustive ABI/mangling and call-lowering test for AArch64 SVE scalable types and tuple types, with both current and `-fclang-abi-compat=17` behavior. The declarations enumerate scalar scalable types (`__SV*`) and tuple aggregates (`__clang_sv*`), while `foo()` forces all call paths, coercions, byval cases, and mangled names to appear in IR. This is a dense compatibility matrix; the main risks are silent name changes, tuple passing convention drift, or compat-mode regressions.
