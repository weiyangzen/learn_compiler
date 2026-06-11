# Research: sources/llvm-project/clang/lib/Headers/spirvintrin.h

Source group: `group-004941-b544f7ca3391`
Grouped report: `Docs/researches/groups/group-004941-b544f7ca3391_research.md`

## `sources/llvm-project/clang/lib/Headers/spirvintrin.h`
Defines SPIR-V GPU runtime helper intrinsics for device code only, rejected unless `__SPIRV__` and included through `<gpuintrin.h>`. Key symbols are SPIR-V address-space aliases (`__gpu_private`, `__gpu_global`, etc.), OpenMP declare-target/variant pragmas, and wrappers around SPIR-V builtins for grid/workgroup/subgroup queries, ballot/shuffle/barrier, and termination; integration role is to present a uniform GPU intrinsic surface for SPIR-V offload backends. Risks/study notes: several helpers explicitly document incorrectness beyond 64 lanes (`__gpu_lane_mask`, `__gpu_ballot`), some operations are stubbed/no-op (`__gpu_sync_lane`, pointer locality tests, suspend), and `_DEFAULT_FN_ATTRS` is assumed to come from the including GPU header.
