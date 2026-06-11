# Research: sources/llvm-project/clang/test/OpenMP/split_offload_codegen.cpp

Source group: `group-005916-364459b1abe1`
Grouped report: `Docs/researches/groups/group-005916-364459b1abe1_research.md`

## `sources/llvm-project/clang/test/OpenMP/split_offload_codegen.cpp`
Offload regression for `split` inside `#pragma omp target`, with separate host and NVPTX device checks. `host_split_in_target` maps `n`, then runs a split-transformed loop in the target region; host IR must show `.split.iv` plus `__tgt_target_kernel`, and device IR must show the offloading entry with `.split.iv`. Dependencies are OpenMP offload outlining and split transformation on both compilation sides. Risk is host-only transformation or mismatch between host-generated offload metadata and device loop lowering.
