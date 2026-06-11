# Research: sources/llvm-project/clang/test/OpenMP/parallel_masked_target.cpp

Source group: `group-005897-d6dd242b206a`
Grouped report: `Docs/researches/groups/group-005897-d6dd242b206a_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_masked_target.cpp`
Purpose: offload-device-only codegen test for `parallel masked` and `parallel master` under `#pragma target` with `-fopenmp-targets=nvptx64`. Runtime dependencies and IR shape mirror the host `parallel_masked.cpp` test, confirming the same `__kmpc_masked`/`__kmpc_master` ABI is emitted for device code. Integration role: checks offload codegen path consistency; risk is ABI/lowering divergence between host and device backends.
