# Research: sources/llvm-project/clang/test/OpenMP/assumes_include_nvptx.cpp

Source group: `group-005843-0124c125f944`
Grouped report: `Docs/researches/groups/group-005843-0124c125f944_research.md`

## `sources/llvm-project/clang/test/OpenMP/assumes_include_nvptx.cpp`
- Purpose: checks how `omp assumes` metadata propagates during OpenMP offload compilation, especially to included device-library declarations/template instantiations rather than kernels.
- Configuration: separate host/device `clang_cc1` invocations for NVPTX offload, multiple host triples, inclusion of `__clang_openmp_device_functions.h`, and IR checking on the device side.
- Important symbols: template `foo<T>()` calling `cos`, template `complex_reduction<T>()` calling `foo<T>()` and `sin` inside `#pragma omp target`, file-scope `#pragma omp assumes ext_check_that_this_is_attached_to_included_functions_and_template_instantiations`.
- Dependencies: OpenMP offloading pipeline, NVPTX target device compilation, wrapper headers, math builtins (`sin`/`cos` lowering), and LLVM IR attribute attachment.
- Integration role: verifies that included/intrinsic-like function declarations and instantiated calls get `llvm.assume` attributes, while generated offloading kernels do not.
- Risks: comments note a TODO around OMPIRBuilder default attributes, so behavior here may change when builder-side attribute propagation is improved.
- Study notes: the negative check on kernel attributes is as important as the positive checks on `sinf`/`sind`; it defines current propagation boundaries.
