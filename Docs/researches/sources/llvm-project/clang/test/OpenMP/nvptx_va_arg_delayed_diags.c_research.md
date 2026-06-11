# Research: sources/llvm-project/clang/test/OpenMP/nvptx_va_arg_delayed_diags.c

Source group: `group-005892-9be7ac88ad59`
Grouped report: `Docs/researches/groups/group-005892-9be7ac88ad59_research.md`

## `sources/llvm-project/clang/test/OpenMP/nvptx_va_arg_delayed_diags.c`
- Purpose: verifies when `va_arg` rejection for NVPTX/CUDA device code is immediate versus delayed until a function is actually offloaded.
- Key configuration: `IMMEDIATE`, `DELAYED`, and `DIAGS` macros select three modes; host BC is generated from `i386` and then consumed by NVPTX device compilation.
- Important symbols: `foo` becomes an immediate `declare target` case; `t1` is diagnosed either directly or only when called inside `#pragma omp target` from `main`.
- Dependencies/integration: tests interaction between builtin varargs handling and OpenMP device reachability.
- Risks/study notes: behavior depends on whether the function is explicitly marked target-visible or only transitively referenced; note locations (“called by 'main'”) are part of the contract.
