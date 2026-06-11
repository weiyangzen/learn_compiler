# Research: sources/llvm-project/clang/test/OpenMP/spirv_kernel_addrspace.cpp

Source group: `group-005916-364459b1abe1`
Grouped report: `Docs/researches/groups/group-005916-364459b1abe1_research.md`

## `sources/llvm-project/clang/test/OpenMP/spirv_kernel_addrspace.cpp`
SPIR-V offload codegen test verifying kernel parameter address spaces for mapped OpenMP target regions, with and without `teams`. The only real symbol is `main` with local array `x[32]`; the `CHECK` asserts the generated `spir_kernel` signature uses `ptr addrspace(1)` arguments, matching device-global memory expectations. Dependencies are host/device split compilation via `-fopenmp-targets=spirv64-intel` and Clang’s SPIR-V OpenMP ABI lowering. Risk is ABI drift in kernel argument address spaces; study this as a narrow contract test for offload entry signatures, not loop logic.
