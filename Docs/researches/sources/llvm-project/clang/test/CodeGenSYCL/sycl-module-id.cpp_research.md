# Research: sources/llvm-project/clang/test/CodeGenSYCL/sycl-module-id.cpp

Source group: `group-005799-32cd21387a54`
Grouped report: `Docs/researches/groups/group-005799-32cd21387a54_research.md`

## `sources/llvm-project/clang/test/CodeGenSYCL/sycl-module-id.cpp`
- Purpose: Verifies `sycl-module-id` function attribute is attached to both generated kernels and `sycl_external` functions.
- Important symbols/config: `kernel_single_task<KN>(K{})`, `ext(int)`; checks attribute value equals `source_filename`.
- Dependencies/integration/risk: Module ID is metadata-like but ABI/tooling relevant for offload packaging. Risk is inconsistent module IDs between kernels and externals.
