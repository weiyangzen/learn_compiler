# Research: sources/llvm-project/llvm/cmake/modules/TensorFlowCompile.cmake

Source group: `group-006143-fb7452915471`
Grouped report: `Docs/researches/groups/group-006143-fb7452915471_research.md`

## `sources/llvm-project/llvm/cmake/modules/TensorFlowCompile.cmake`
Purpose: helper layer for downloading/generating TensorFlow SavedModels and compiling them into AOT object/header pairs for LLVM ML use cases. Important symbols: `tf_get_absolute_path`, `tf_get_model`, `generate_mock_model`, `tf_compile`, `tf_find_and_compile`; outputs flow through `GeneratedMLSources`, `MLDeps`, `MLLinkDeps`. Dependencies: `Python3_EXECUTABLE`, `TENSORFLOW_AOT_COMPILER`, `LLVM_HOST_TRIPLE`, optional override variables `LLVM_OVERRIDE_MODEL_HEADER_*` / `OBJECT_*`. Integration role: bridges model assets into native build artifacts and compile definitions like `LLVM_HAVE_TF_AOT_*`. Risks: network download/extract behavior is implicit, URL parsing is brittle, and `tf_compile` depends on external TensorFlow tooling; autogen models are explicitly test-only. Study notes: `tf_find_and_compile` is the policy entry point; it selects override/download/autogenerate/local paths before delegating.
