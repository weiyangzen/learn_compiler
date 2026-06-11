# Research: sources/llvm-project/clang/test/CodeGenSYCL/debug-info-kernel-variables.cpp

Source group: `group-005799-32cd21387a54`
Grouped report: `Docs/researches/groups/group-005799-32cd21387a54_research.md`

## `sources/llvm-project/clang/test/CodeGenSYCL/debug-info-kernel-variables.cpp`
- Purpose: Verifies debug info for SYCL device functions uses stack allocations in the alloca address space.
- Important symbols/config: `parallel_for`, `my_kernel`, `my_host`; checks `#dbg_declare` on `%my_param.addr` and `%my_local` plus `DW_OP_xderef` expressions.
- Dependencies/integration/risk: Combines SYCL device codegen with LLVM debug metadata. Risk is debug info pointing at parameter SSA values instead of stack homes.
