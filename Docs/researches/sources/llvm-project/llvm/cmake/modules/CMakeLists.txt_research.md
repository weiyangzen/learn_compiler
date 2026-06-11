# Research: sources/llvm-project/llvm/cmake/modules/CMakeLists.txt

Source group: `group-006142-efdf5d849610`
Grouped report: `Docs/researches/groups/group-006142-efdf5d849610_research.md`

## `sources/llvm-project/llvm/cmake/modules/CMakeLists.txt`
- Purpose: generates LLVM package/export CMake files for both build tree and install tree, including `LLVMExports.cmake`, `LLVMBuildTreeOnlyTargets.cmake`, `LLVMConfig.cmake`, and `LLVMConfigVersion.cmake`.
- Important symbols/configuration: global properties `LLVM_EXPORTS`, `LLVM_EXPORTS_BUILDTREE_ONLY`, `LLVM_LIBS`; variables `LLVM_CONFIG_*`, `LLVM_EXPORTS_FILE`, `LLVM_BUILDTREEONLY_EXPORTS_FILE`; removes `intrinsics_gen`, `omp_gen`, `vt_gen` from `LLVM_COMMON_DEPENDS` for exported configs.
- Dependencies/integration: includes `ExtendPath`, `LLVMDistributionSupport`, `FindPrefixFromConfig`; relies on `get_config_exports_includes`, `install_distribution_exports`, `add_llvm_install_targets`. This is the packaging bridge between in-tree build metadata and downstream `find_package(LLVM)`.
- Risks/study notes: export generation depends on accurate global property population elsewhere, especially from `AddLLVM.cmake`. The explicit copy of nearby `.cmake` files into the build-tree package directory is compatibility glue and may hide stale-module issues if source/binary trees diverge.
