# Research: sources/llvm-project/clang/lib/Headers/nvptxintrin.h

Source group: `group-004938-48004c567745`
Grouped report: `Docs/researches/groups/group-004938-48004c567745_research.md`

## `sources/llvm-project/clang/lib/Headers/nvptxintrin.h`

- Purpose: NVPTX-specific GPU intrinsic facade used through `<gpuintrin.h>`, exposing execution geometry, warp operations, memory-space queries, synchronization, and thread control for NVIDIA backends.
- Important symbols/configuration:
  - Guardrails:
    - Requires `__NVPTX__`.
    - Forbids direct inclusion unless `__GPUINTRIN_H` is already set.
    - Defines `__CUDA_ARCH__` as `0` if absent, enabling architecture-gated declarations.
  - OpenMP offload integration:
    - `_Pragma("omp begin declare target device_type(nohost)")`
    - `_Pragma("omp begin declare variant match(device = {arch(nvptx64)})")`
    - Matching end pragmas close the variant/target region.
  - Address-space aliases:
    - `__gpu_private`, `__gpu_constant`, `__gpu_local`, `__gpu_global`, `__gpu_generic` map to numeric LLVM/NVPTX address spaces.
  - Core wrappers:
    - Grid/block/thread queries: `__gpu_num_blocks_*`, `__gpu_block_id_*`, `__gpu_num_threads_*`, `__gpu_thread_id_*`.
    - Warp info: `__gpu_num_lanes`, `__gpu_lane_id`, `__gpu_lane_mask`.
    - Collectives/sync: `__gpu_read_first_lane_u32`, `__gpu_ballot`, `__gpu_sync_threads`, `__gpu_sync_lane`, `__gpu_shuffle_idx_u32`.
    - Arch >= 700 only: `__gpu_match_any_u32/u64`, `__gpu_match_all_u32/u64`, with companion `*_impl` macros as feature markers.
    - Pointer space tests: `__gpu_is_ptr_local`, `__gpu_is_ptr_private`.
    - Control: `__gpu_exit`, `__gpu_thread_suspend`.
- Dependencies:
  - Heavy reliance on NVVM/Clang builtins such as `__nvvm_read_ptx_sreg_*`, `__nvvm_shfl_sync_idx_i32`, `__nvvm_vote_ballot_sync`, `__syncthreads`, `__nvvm_match_*`, `__nvvm_isspacep_*`, `__nvvm_exit`, and `__nvvm_reflect`.
  - Uses `_DEFAULT_FN_ATTRS`, which must come from the including GPU intrinsic framework rather than this header.
- Integration role:
  - Acts as the NVIDIA specialization layer behind a higher-level GPU abstraction header.
  - The declare-variant pragmas suggest it is meant to be selected automatically in OpenMP offload builds targeting `nvptx64`.
  - Wrapper naming (`__gpu_*`) indicates an attempt to present backend-neutral GPU operations over NVPTX-specific builtins.
- Risks:
  - Several APIs downcast `uint64_t __lane_mask` to `uint32_t`; that matches 32-lane warps here but encodes NVIDIA assumptions directly.
  - `__gpu_read_first_lane_u32` uses `__builtin_ffs(__mask) - 1`; a zero lane mask would yield an invalid lane index.
  - `__gpu_shuffle_idx_u32` masks inactive lanes to mimic AMDGPU behavior, so semantic alignment across backends is deliberate but subtle.
  - `__gpu_match_all_*` computes and ignores `predicate`; callers only get the returned mask.
  - `__gpu_thread_suspend` embeds inline PTX and only executes it when reflected architecture is >= 700.
- Study notes:
  - This file is best read as a portability layer from generic GPU concepts to NVVM intrinsics.
  - The `*_impl` macros are likely compile-time capability flags for shared GPU headers.
  - Architecture gating is split between preprocessor checks (`__CUDA_ARCH__ >= 700`) and runtime-like reflection (`__nvvm_reflect("__CUDA_ARCH")`).
