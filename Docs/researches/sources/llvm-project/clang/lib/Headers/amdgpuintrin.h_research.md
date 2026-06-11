# Research: sources/llvm-project/clang/lib/Headers/amdgpuintrin.h

Source group: `group-004923-a439862836f4`
Grouped report: `Docs/researches/groups/group-004923-a439862836f4_research.md`

## `sources/llvm-project/clang/lib/Headers/amdgpuintrin.h`
- Purpose: AMDGPU-specific backend header that exposes a portable `__gpu_*` surface for grid/workgroup/lane queries, sync, ballot/shuffle, pointer-space checks, and termination/sleep.
- Symbols/configuration: hard-gated by `__AMDGPU__` and `__GPUINTRIN_H`; wraps contents in OpenMP `declare target`/`declare variant` pragmas for `arch(amdgcn)`; defines address-space aliases `__gpu_private/constant/local/global/generic`.
- Dependencies/integration: relies entirely on Clang AMDGCN builtins such as `__builtin_amdgcn_grid_size_*`, `workgroup_id_*`, `ballot_w64`, `ds_bpermute`, `read_exec`, `fence`, and `endpgm`; `_DEFAULT_FN_ATTRS` must come from the including umbrella header.
- Risks/study notes: several APIs accept `__lane_mask` but ignore it except in `__gpu_ballot`; block count helpers assume exact grid/workgroup divisibility; shuffle width math assumes a valid subgroup width; pointer-space predicates use explicit address-space casts that are ABI-relevant.
