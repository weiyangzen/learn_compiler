# Research: sources/llvm-project/llvm/cmake/modules/LLVMConfig.cmake.in

Source group: `group-006143-fb7452915471`
Grouped report: `Docs/researches/groups/group-006143-fb7452915471_research.md`

## `sources/llvm-project/llvm/cmake/modules/LLVMConfig.cmake.in`
Purpose: template for the installed/build-tree `LLVMConfig.cmake` package file exposed by `find_package(LLVM)`. Important configuration: exports version/build flags, target triples, enabled optional deps (`FFI`, `ZLIB`, `zstd`, `LibXml2`, `CURL`, `httplib`, `DIASDK`), directories, plugin settings, `LLVM_AVAILABLE_LIBS`, and includes generated exports plus `LLVM-Config.cmake`. Dependencies: CMake package discovery for optional third-party libs; generated substitutions like `@LLVM_CONFIG_INCLUDE_EXPORTS@`. Integration role: establishes the global variables consumed by downstream projects and marks `LLVM_TARGETS_CONFIGURED` before including helper logic. Risks: installed vs build-tree paths differ, so stale substitutions or missing optional packages can break downstream consumers; imported targets are only included if `LLVMSupport` is absent. Study notes: this file is data-heavy; pair it with `LLVM-Config.cmake` to see how variable state drives library mapping.
