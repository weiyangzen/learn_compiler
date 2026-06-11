# Research: sources/llvm-project/clang/include/clang/Basic/OpenCLExtensions.def

Source group: `group-004792-9dcd89835d6b`
Grouped report: `Docs/researches/groups/group-004792-9dcd89835d6b_research.md`

## `sources/llvm-project/clang/include/clang/Basic/OpenCLExtensions.def`
- Master OpenCL extension/feature catalog with pragma requirements and version/core metadata.
- Important content:
  - Supports two inclusion styles: `OPENCLEXTNAME(ext)` or `OPENCL_GENERIC_EXTENSION(ext, pragma, avail, core, opt)`.
  - Encodes plain extensions, core features, and optional core features with minimum availability and version masks.
  - Covers Khronos, Clang-specific, AMD, Intel, and OpenCL C 3.0 feature macros such as `__opencl_c_*`.
- Dependencies/configuration:
  - Uses mask constants like `OCL_C_20`, `OCL_C_30`, `OCL_C_11P`; those come from `OpenCLOptions.h`.
- Integration role:
  - Feeds `OpenCLOptions` initialization and likely macro emission/diagnostic logic from a single table.
- Risks:
  - Table semantics are subtle: pragma-needed, available, core, and optional-core are independent dimensions.
  - Misclassification changes both feature availability and whether `#pragma OPENCL EXTENSION` matters.
- Study notes:
  - The comment explains the model well; core and optional core are intentionally distinct.
