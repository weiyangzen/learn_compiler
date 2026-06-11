# Research: sources/llvm-project/clang/lib/Headers/gpuintrin.h

Source group: `group-004934-06ed5d22c644`
Grouped report: `Docs/researches/groups/group-004934-06ed5d22c644_research.md`

## `sources/llvm-project/clang/lib/Headers/gpuintrin.h`
- **Purpose:** portable GPU helper header that normalizes lane, block, thread, shuffle, scan, and match operations across GPU backends. The comments explicitly position it for OpenMP, HIP, CUDA, and OpenCL source.
- **Important symbols/configuration:** `_DEFAULT_FN_ATTRS` becomes `__attribute__((device))` under HIP/CUDA and empty otherwise. Backend selection is compile-time:
  - `__NVPTX__` → `<nvptxintrin.h>`
  - `__AMDGPU__` → `<amdgpuintrin.h>`
  - `__SPIRV__` → `<spirvintrin.h>`
  - otherwise error unless `_OPENMP` is defined
  It also declares OpenMP target/variant regions and defines `__gpu_kernel` plus dimension constants `__GPU_X_DIM`, `__GPU_Y_DIM`, `__GPU_Z_DIM`.
- **API surface:** thin wrappers for grid/block/thread queries, first-lane helpers, 64-bit and floating-point “read first lane,” indexed shuffles, macro-generated prefix/suffix scans, and lane-wide reductions for add/and/or/xor/min/max/minnum/maxnum. `__gpu_match_any_*` and `__gpu_match_all_*` are provided unless the target header predefines implementation guards.
- **Dependencies:** expects the target-specific headers to provide primitives such as `__gpu_num_blocks_x`, `__gpu_lane_id`, `__gpu_num_lanes`, `__gpu_read_first_lane_u32`, `__gpu_shuffle_idx_u32`, and `__gpu_ballot`. It also depends on Clang builtins including `__builtin_bit_cast`, `__builtin_ffsll`, `__builtin_ctzg`, `__builtin_clzg`, `__builtin_elementwise_minnum`, and `__builtin_elementwise_maxnum`.
- **Integration role:** this header is the common abstraction layer above backend intrinsics. It lets frontend/runtime code express subgroup-style operations once, while backend headers supply the hardware-specific primitives.
- **Risks:** the code assumes a nonzero active lane mask in several places; for example `__gpu_first_lane_id(0)` yields `__builtin_ffsll(0) - 1`, which underflows into a large `uint64_t`. More importantly, `__gpu_shuffle_idx_u64` explicitly truncates `__lane_mask` to `uint32_t`, which is a visible correctness risk on 64-lane targets. The generated scan/reduction logic is macro-heavy, so stepping and diagnostics will be harder than with handwritten functions.
- **Study notes:** `__DO_LANE_OPS` is the core generator. For each operation/type pair it emits three functions: suffix scan, prefix scan, and a lane-wide result helper that reads the first lane after a suffix scan. The `match_any` implementation is iterative and ballot-driven rather than using a single dedicated backend builtin.
