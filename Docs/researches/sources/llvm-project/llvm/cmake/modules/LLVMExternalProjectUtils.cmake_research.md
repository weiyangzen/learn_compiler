# Research: sources/llvm-project/llvm/cmake/modules/LLVMExternalProjectUtils.cmake

Source group: `group-006143-fb7452915471`
Grouped report: `Docs/researches/groups/group-006143-fb7452915471_research.md`

## `sources/llvm-project/llvm/cmake/modules/LLVMExternalProjectUtils.cmake`
Purpose: framework for bootstrapping/building external subprojects against LLVM, optionally with just-built LLVM/Clang toolchains. Important symbols: `llvm_ExternalProject_BuildCmd`, `is_msvc_triple`, `llvm_ExternalProject_Add`; many knobs like `USE_TOOLCHAIN`, `ENABLE_FORTRAN`, `TOOLCHAIN_TOOLS`, `PASSTHROUGH_PREFIXES`, `TARGET_TRIPLE`, `RUNTIME_LIBRARIES`. Dependencies: CMake `ExternalProject`, LLVM build vars (`LLVM_RUNTIME_OUTPUT_INTDIR`, `LLVM_CONFIG_PATH`, `LLVM_HOST_TRIPLE`, `LLVM_ENABLE_LIBXML2`, etc.), host tools (`clang`, `lld`, `llvm-ar`, `llvm-rc`, `llvm-mt`). Integration role: used for runtimes and adjacent projects that need a staged configure/build/install pipeline synchronized with the main tree. Risks: lots of platform branching; build correctness depends on propagating the right cache vars, triple, sysroot, and resource dir; makefile mode uses a file lock to avoid binary-dir corruption. Study notes: the core pattern is “collect toolchain binaries and cache passthroughs, then drive `ExternalProject_Add` with explicit compiler/linker/tool settings.”
