# Research: sources/llvm-project/clang/test/CodeGenSYCL/kernel-caller-entry-point.cpp

Source group: `group-005799-32cd21387a54`
Grouped report: `Docs/researches/groups/group-005799-32cd21387a54_research.md`

## `sources/llvm-project/clang/test/CodeGenSYCL/kernel-caller-entry-point.cpp`
- Purpose: Large end-to-end test for `[[clang::sycl_kernel_entry_point]]` host rewriting and device kernel-caller generation across host OSes and device targets.
- Important symbols/config: `sycl_kernel_launch`, `single_purpose_kernel_task`, templated `kernel_single_task`, `handler::kernel_entry_point`, ref/rvalue-ref variants, Unicode kernel name type; checks host replacement bodies and target-specific kernel IR (`amdgpu_kernel`, `ptx_kernel`, `spir_kernel`).
- Dependencies/integration/risk: Central SYCL codegen integration test covering name strings, capture materialization, parameter lowering, target ABI differences, and attribute sets. Main study note: host compilation erases kernel bodies into launch calls; device compilation erases the original wrappers and emits kernel entry functions only.
