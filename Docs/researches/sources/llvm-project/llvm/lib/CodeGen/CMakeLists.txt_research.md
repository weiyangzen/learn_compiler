# Research: sources/llvm-project/llvm/lib/CodeGen/CMakeLists.txt

Source group: `group-006275-c6397ca7a4e1`
Grouped report: `Docs/researches/groups/group-006275-c6397ca7a4e1_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/CMakeLists.txt`
- Purpose: defines the `LLVMCodeGen` component library, optional ML/TensorFlow model compilation/linkage, include/header settings, and subdirectories for `SelectionDAG`, `AsmPrinter`, `MIRParser`, and `GlobalISel`.
- Important symbols/configuration: optional ML path variables `LLVM_RAEVICT_MODEL_PATH_DEFAULT` and `LLVM_RAEVICT_MODEL_CURRENT_URL`; `tf_find_and_compile(...)` builds the register-allocation eviction model when `LLVM_HAVE_TF_AOT` is set; `MLLinkDeps`, `GeneratedMLSources`, and `MLDeps` are threaded into the library.
- Dependencies/integration: explicitly lists all translation units in `LLVMCodeGen`, including every file in this work item; links against major LLVM components (`Analysis`, `Core`, `MC`, `Target`, etc.) and pthread/ML extras.
- Risks/study notes: this is the build integration point for CodeGen; ML-enabled builds materially change generated sources and link deps, so configuration drift here affects both buildability and feature presence.
