# Research: sources/llvm-project/llvm/cmake/modules/LLVMDistributionSupport.cmake

Source group: `group-006143-fb7452915471`
Grouped report: `Docs/researches/groups/group-006143-fb7452915471_research.md`

## `sources/llvm-project/llvm/cmake/modules/LLVMDistributionSupport.cmake`
Purpose: distribution-packaging utilities for slicing LLVM/subprojects into installable distributions and export sets. Important symbols: `llvm_distribution_build_target_map`, `get_llvm_distribution`, `get_target_export_arg`, `get_config_exports_includes`, `install_distribution_exports`, `llvm_distribution_add_targets`. Dependencies: global properties (`LLVM_DISTRIBUTION_FOR_*`, `*_HAS_EXPORTS`, `LLVM_DISTRIBUTION_ERRORS`), variables like `LLVM_DISTRIBUTION_COMPONENTS`, `LLVM_DISTRIBUTIONS`, `LLVM_STRICT_DISTRIBUTIONS`, install helpers `add_llvm_install_targets`. Integration role: centralizes mapping from build targets to package/export components, including multi-distribution cases. Risks: duplicate membership and umbrella-target mismatches accumulate delayed errors in strict mode; install targets are required per component or packaging fails with `SEND_ERROR`. Study notes: understand the default unnamed-distribution sentinel `"<DEFAULT>"` and the distinction between export naming for LLVM (`Exports`) vs others (`Targets`).
