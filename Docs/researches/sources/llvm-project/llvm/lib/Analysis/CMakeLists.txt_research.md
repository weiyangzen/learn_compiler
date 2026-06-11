# Research: sources/llvm-project/llvm/lib/Analysis/CMakeLists.txt

Source group: `group-006250-953ecb832da1`
Grouped report: `Docs/researches/groups/group-006250-953ecb832da1_research.md`

## `sources/llvm-project/llvm/lib/Analysis/CMakeLists.txt`
- Purpose: builds the `LLVMAnalysis` component library and configures special compile/link behavior for ML support and floating-point-sensitive constant folding.
- Important symbols/config:
  - Optional TensorFlow/TFLite setup via `LLVM_HAVE_TF_AOT` / `LLVM_HAVE_TFLITE`.
  - `LLVM_INLINER_MODEL_PATH_DEFAULT`, `LLVM_INLINER_MODEL_CURRENT_URL`, `tf_find_and_compile(...)`, `${GeneratedMLSources}`, `${MLDeps}`, `${MLLinkDeps}`.
  - Per-source compile flags for `ConstantFolding.cpp`:
    - MSVC: `/fp:except`
    - GNU/Clang: `-ftrapping-math`
    - both disable PCH for that file.
  - `add_llvm_component_library(LLVMAnalysis ...)` explicitly lists all implementation units, including the files in this group.
  - `check_cxx_symbol_exists(logf128 math.h HAS_LOGF128)` then `target_compile_definitions(... HAS_LOGF128)`.
- Dependencies: CMake helpers for LLVM component libraries, optional TensorFlow tooling, math library symbol probing.
- Integration role: determines which analysis sources are compiled, how ML-generated sources are incorporated, and where special FP semantics are required.
- Risks:
  - Constant folding correctness depends on host FP exception behavior and these compile flags.
  - ML model build/link behavior is configuration-sensitive and partly cache-driven.
- Study notes: this file is the authoritative manifest for the `LLVMAnalysis` library contents in this subset.
