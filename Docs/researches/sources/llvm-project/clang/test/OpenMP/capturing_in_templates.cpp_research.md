# Research: sources/llvm-project/clang/test/OpenMP/capturing_in_templates.cpp

Source group: `group-005846-0c612ad62ca0`
Grouped report: `Docs/researches/groups/group-005846-0c612ad62ca0_research.md`

## `sources/llvm-project/clang/test/OpenMP/capturing_in_templates.cpp`
Purpose: offload codegen regression for template-dependent local construction inside a target region. Important symbols are `pair`, `make_pair`, and the nested loops in `main` that create `auto foo = make_pair(i * i, j * j);` under `#pragma omp target`. Dependencies are template instantiation during device outlining and libomptarget host stub generation (`__tgt_target_kernel`). Integration role: checks that the target region is emitted as an offload kernel and that a call to instantiated `make_pair` remains visible in generated IR. Risk/study note: this guards against capture/instantiation bugs in target outlining, especially when local temporaries come from forwarding-reference templates.
