# Research: sources/llvm-project/llvm/cmake/modules/LLVM-Build.cmake

Source group: `group-006142-efdf5d849610`
Grouped report: `Docs/researches/groups/group-006142-efdf5d849610_research.md`

## `sources/llvm-project/llvm/cmake/modules/LLVM-Build.cmake`
- Purpose: manages LLVM component metadata for `llvm-config`-style component queries and resolves component-library link dependencies.
- Important symbols/configuration: `LLVMBuildGenerateCFragment(OUTPUT ...)` emits a C array of `AvailableComponent` records; `LLVMBuildResolveComponentsLink()` materializes component-library links using `LLVM_LINK_COMPONENTS`, `LLVM_COMPONENT_NAME`, `LLVM_LIBTYPE`.
- Dependencies/integration: consumes global property `LLVM_COMPONENT_LIBS` and target/global properties populated by `add_llvm_component_library` / `add_llvm_component_group` in `AddLLVM.cmake`; calls `llvm_map_components_to_libnames`.
- Risks/study notes: component naming normalization strips `LLVM` prefixes and lowercases aggressively, matching `llvm-config` conventions. The special `Engine` augmentation depends on whether the native target advertises JIT support, so component closure is partly dynamic at configure time.
