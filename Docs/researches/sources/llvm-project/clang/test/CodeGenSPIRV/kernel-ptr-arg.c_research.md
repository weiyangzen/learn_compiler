# Research: sources/llvm-project/clang/test/CodeGenSPIRV/kernel-ptr-arg.c

Source group: `group-005799-32cd21387a54`
Grouped report: `Docs/researches/groups/group-005799-32cd21387a54_research.md`

## `sources/llvm-project/clang/test/CodeGenSPIRV/kernel-ptr-arg.c`
- Purpose: Verifies pointer parameter address spaces on SPIR-V functions versus `device_kernel` entry points.
- Important symbols/config: `func(int*)`, `kernel(int*)`, `kernel_spec(address_space(2) int*)`; kernel args become AS1/AS2, internal call to `func` uses plain `ptr`.
- Dependencies/integration/risk: Tests kernel ABI rewriting plus explicit cast from AS2 to generic. Risk is leaking kernel ABI address spaces into internal function signatures.
