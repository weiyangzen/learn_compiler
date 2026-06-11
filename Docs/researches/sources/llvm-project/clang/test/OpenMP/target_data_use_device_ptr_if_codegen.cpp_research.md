# Research: sources/llvm-project/clang/test/OpenMP/target_data_use_device_ptr_if_codegen.cpp

Source group: `group-005920-5abaedc9621c`
Grouped report: `Docs/researches/groups/group-005920-5abaedc9621c_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_data_use_device_ptr_if_codegen.cpp`
Purpose: regression for `target data use_device_ptr` combined with an `if(...)` clause and a nested `target is_device_ptr(...)` region.

Important symbols/configuration:
- `add_one(float *b, int dm)` is the only test function.
- `[[MYSIZE00]]` and `[[MTYPE00]]` verify offload descriptor tables for `map(tofrom:b[:1])` plus attached pointer handling.
- The outer directive is `target data ... use_device_ptr(b) if(dm == 0)`.
- Inside it, a nested `#pragma omp target is_device_ptr(b)` validates reuse of the device pointer.
- `SIMD-ONLY1` checks ensure no `__kmpc` or `__tgt` calls under `-fopenmp-simd`.

Dependencies/integration:
- Depends on Clang’s conditional offload lowering and propagation of device-pointer substitution into nested target regions.
- Validates both data environment setup and kernel launch emission.

Risks:
- This test assumes a specific lowering strategy: outer `target data` generates begin/end calls and inner target generates two `__tgt_target` calls as checked.
- Control-flow and temporary materialization checks are fragile.

Study notes:
- The interesting edge is not just `if(dm == 0)`, but that the inner `is_device_ptr(b)` must see the substituted pointer produced by the enclosing `use_device_ptr`.
