# Research: sources/llvm-project/clang/test/OpenMP/target_offload_mandatory_codegen.cpp

Source group: `group-005929-82f23b7ed465`
Grouped report: `Docs/researches/groups/group-005929-82f23b7ed465_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_offload_mandatory_codegen.cpp`
Purpose: verifies host IR generated under `-fopenmp-offload-mandatory`, where failed offload must not silently fall back to host execution.

- Key setup: host compilation for `powerpc64le` with `nvptx64-nvidia-cuda` offload target and `-fopenmp-offload-mandatory`; only `MANDATORY` FileCheck prefix is used.
- Important symbols: declare-target `foo`, `device_type(nohost)` declare-target `bar`, and host functions `host`, `host_if(bool)`, `host_dev(int)`.
- `host()` check shows standard target-kernel launch setup via `__tgt_target_kernel`, followed by branch on nonzero return to `omp_offload.failed` that ends in `unreachable`; there is no host fallback path.
- `host_if(bool)` is stricter: if the `if(cond)` is false, the generated `omp_if.else` block is also `unreachable`, reflecting mandatory-offload semantics even when normal OpenMP would execute on host.
- `host_dev(int)` confirms the requested device id is sign-extended into the runtime call while preserving the same failure-to-`unreachable` behavior.
- Dependencies: OpenMP runtime ABI (`__tgt_target_kernel`, `__tgt_kernel_arguments` layout), declare-target handling, `device_type(nohost)`, mandatory-offload policy.
- Integration role: ABI-level regression guard for codegen decisions around fallback elimination and failure handling.
- Risks/study notes: this file is tightly coupled to runtime-call shape and control-flow lowering; any effort to change offload-failure semantics or kernel-argument struct fields will need coordinated updates here.
