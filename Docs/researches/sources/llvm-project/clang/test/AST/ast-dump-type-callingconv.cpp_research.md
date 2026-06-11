# Research: sources/llvm-project/clang/test/AST/ast-dump-type-callingconv.cpp

Source group: `group-005031-4251dbe5ccfd`
Grouped report: `Docs/researches/groups/group-005031-4251dbe5ccfd_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-type-callingconv.cpp`
Purpose: checks that AST dumps preserve AArch64-specific calling-convention/type attributes on function declarations. Important symbols are `foo1`, `foo2`, and `foo3` with `device_kernel`, `aarch64_vector_pcs`, and `aarch64_sve_pcs`. Dependencies/integration: target triple is `aarch64`, so the test is ABI-oriented; risk is limited to attribute spelling or function type-printing changes.
