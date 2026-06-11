# Research: sources/llvm-project/clang/test/OpenMP/amdgcn_target_global_constructor.cpp

Source group: `group-005842-0913062d15e2`
Grouped report: `Docs/researches/groups/group-005842-0913062d15e2_research.md`

## `sources/llvm-project/clang/test/OpenMP/amdgcn_target_global_constructor.cpp`
Purpose: verifies device-side global constructor/destructor emission for a `declare target` global object with nontrivial ctor/dtor. Important symbols are `struct S`, global `S A`, `foo()`, synthesized `__cxx_global_var_init`, `__dtor_A`, and `llvm.global_ctors/dtors`; checks also assert standard OpenMP runtime globals in addrspace(1). Dependencies are C++ global init/destroy lowering plus declare-target device emission. Risk/study note: destructor emission on device is easy to regress because it crosses C++ ABI and offload-global registration logic.
