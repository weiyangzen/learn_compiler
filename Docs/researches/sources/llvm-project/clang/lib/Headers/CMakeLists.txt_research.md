# Research: sources/llvm-project/clang/lib/Headers/CMakeLists.txt

Source group: `group-004920-c5b1d44ce371`
Grouped report: `Docs/researches/groups/group-004920-c5b1d44ce371_research.md`

## `sources/llvm-project/clang/lib/Headers/CMakeLists.txt`
Purpose: defines Clang resource-header packaging, generation, copy-to-build-dir behavior, per-architecture grouping, and installation components. Important symbols/configuration are the many header lists (`core_files`, arch-specific sets, wrapper sets), helper functions `copy_header_to_output_dir`, `clang_generate_header`, `add_header_target`, target-specific generated-header lists, `clang-resource-headers`, and install rules/components. Dependencies are CMake, `clang_tablegen`, `GetClangResourceDir`, target lists like `LLVM_TARGETS_TO_BUILD`, and feature toggles such as `CLANG_ENABLE_HLSL`; integration role is resource-header build/install orchestration rather than runtime code. Risks/study notes: this file is maintenance-heavy and a visible source of packaging bugs; in the prompt, `clang-resource-headers` depends on many per-group targets but omits at least `gpu-resource-headers` and `llvm-offload-resource-headers`, and `add_header_target("llvm-offload-resource-headers" ...)` is wired to `${llvm_libc_wrapper_files}` instead of `${llvm_offload_wrapper_files}`.
