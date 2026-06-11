# Research: sources/llvm-project/clang/lib/Headers/__clang_cuda_builtin_vars.h

Source group: `group-004920-c5b1d44ce371`
Grouped report: `Docs/researches/groups/group-004920-c5b1d44ce371_research.md`

## `sources/llvm-project/clang/lib/Headers/__clang_cuda_builtin_vars.h`
Purpose: provides CUDA built-in variables (`threadIdx`, `blockIdx`, `blockDim`, `gridDim`, `warpSize`) in Clang using getter-backed properties that lower to NVVM/PTX special-register reads. Important symbols are macros `__CUDA_DEVICE_BUILTIN`, `__CUDA_DISALLOW_BUILTINVAR_ACCESS`, the four `__cuda_builtin_*_t` structs, and weak `extern const` declarations for the globals. Dependencies are forward-declared `uint3`/`dim3` and NVVM builtin functions like `__nvvm_read_ptx_sreg_tid_x()`, with integration into device-side CUDA compilation. Risks/study notes: semantics intentionally block construction/copy/address-of to match nvcc behavior, and `warpSize` is hardcoded to `32` because the comment states there is no builtin read for `%WARP_SZ`.
