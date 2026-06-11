# Research: sources/llvm-project/clang/test/OpenMP/nvptx_NRVO_variable.cpp

Source group: `group-005882-187eb2fa08b6`
Grouped report: `Docs/researches/groups/group-005882-187eb2fa08b6_research.md`

## `sources/llvm-project/clang/test/OpenMP/nvptx_NRVO_variable.cpp`
- Purpose: NVPTX target-side codegen regression for returning a local object by value from `declare target` code, specifically around NRVO/copy semantics.
- Important symbols/config: `struct S` with default ctor, `bar(S&)`, and `foo()` inside `declare target`. `FileCheck` expects stack allocation for return object, call to `bar`, `llvm.memcpy` from local `s` to return slot, then struct return.
- Dependencies/integration/risk: depends on offload device codegen ABI for aggregate returns. High-value binary/tooling test because miscompiled return-slot/NRVO behavior can surface only on device targets.
