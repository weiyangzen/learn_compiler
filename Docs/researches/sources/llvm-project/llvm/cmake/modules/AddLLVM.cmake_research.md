# Research: sources/llvm-project/llvm/cmake/modules/AddLLVM.cmake

Source group: `group-006142-efdf5d849610`
Grouped report: `Docs/researches/groups/group-006142-efdf5d849610_research.md`

## `sources/llvm-project/llvm/cmake/modules/AddLLVM.cmake`
- Purpose: central LLVM CMake orchestration layer for defining libraries, executables, tools, tests, docs-adjacent install targets, plugin/export behavior, PCH reuse, rpaths, codesigning, cross-tool helpers, and lit test target wiring.
- Important symbols/configuration: `llvm_add_library`, `add_llvm_executable`, `add_llvm_tool`, `add_unittest`, `add_lit_target`, `llvm_update_compile_flags`, `llvm_update_pch`, `add_llvm_symbol_exports`, `llvm_setup_rpath`, `llvm_externalize_debuginfo`, `llvm_codesign`, `process_llvm_pass_plugins`, plus many cache/global properties such as `LLVM_COMMON_DEPENDS`, `LLVM_LINK_COMPONENTS`, `LLVM_COMPONENT_LIBS`, `LLVM_EXPORTS`, `LLVM_LIT_*`.
- Dependencies/integration: includes `GNUInstallDirs`, `LLVMDistributionSupport`, `LLVMProcessSources`, `LLVM-Config`, `DetermineGCCCompatible`; calls many helper modules/functions assumed elsewhere (`llvm_map_components_to_libnames`, `llvm_config`, `get_target_export_arg`, `build_native_tool`, `llvm_install_library_symlink`, `LLVMInstallSymlink.cmake`). It is the hub other subprojects/macros build through.
- Risks/study notes: heavy reliance on mutable directory/global state means call order matters; behavior is platform-branch-heavy and ABI/toolchain-sensitive (export lists, sonames, linker detection, PCH reuse, plugin symbol export). Study target properties and global properties first; many later behaviors depend on earlier variables like `LLVM_ENABLE_LTO`, `LLVM_LINK_LLVM_DYLIB`, `BUILD_SHARED_LIBS`, `LLVM_ENABLE_PLUGINS`, `CMAKE_DISABLE_PRECOMPILE_HEADERS`.
