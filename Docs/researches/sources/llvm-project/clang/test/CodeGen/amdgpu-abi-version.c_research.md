# Research: sources/llvm-project/clang/test/CodeGen/amdgpu-abi-version.c

Source group: `group-005738-50db1d154e67`
Grouped report: `Docs/researches/groups/group-005738-50db1d154e67_research.md`

## `sources/llvm-project/clang/test/CodeGen/amdgpu-abi-version.c`
Purpose: verifies `__builtin_amdgcn_workgroup_size_x()` lowering differs between normal AMDHSA triple and `-llvm` environment triple, including use of `__oclc_ABI_version` and implicitarg/dispatch pointers. Important symbols/config: `foo`, `@__oclc_ABI_version`, intrinsics `llvm.amdgcn.implicitarg.ptr`, `dispatch.ptr`, `workgroup.id.x`, and range/invariant metadata; integration is ABI-version-sensitive builtin expansion. Risks/study notes: offsets into implicit argument blocks are ABI-contract material, so this file guards both version branching and environment-specific simplification.
