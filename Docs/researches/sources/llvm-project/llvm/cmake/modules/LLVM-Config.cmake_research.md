# Research: sources/llvm-project/llvm/cmake/modules/LLVM-Config.cmake

Source group: `group-006143-fb7452915471`
Grouped report: `Docs/researches/groups/group-006143-fb7452915471_research.md`

## `sources/llvm-project/llvm/cmake/modules/LLVM-Config.cmake`
Purpose: user-facing helper layer for mapping LLVM component names/target specifiers to actual CMake link targets and wiring those into `target_link_libraries`. Important symbols: `llvm_config`, `explicit_llvm_config`, `llvm_map_components_to_libnames`, `llvm_expand_pseudo_components`, `llvm_expand_dependencies`, plus recognizers `is_llvm_target_library/specifier`. Dependencies: relies on globals populated by generated config (`LLVM_AVAILABLE_LIBS`, `LLVM_TARGETS_TO_BUILD`, `LLVM_ALL_TARGETS`, `LLVM_NATIVE_ARCH`, target property `LLVM_LINK_COMPONENTS`, global properties like `LLVM_COMPONENT_NAME_*`). Integration role: this is the main post-install API consumers hit after `find_package(LLVM)`; it also reproduces `llvm-config`-style dependency expansion in CMake. Risks: behavior is sensitive to configuration order (`LLVM_TARGETS_CONFIGURED` gate), target naming conventions, and pseudo-components like `native`/`engine`; missing or omitted targets intentionally hard-fail. Study notes: the file separates “name normalization” from “topological dependency closure”, which is the core flow to understand.
