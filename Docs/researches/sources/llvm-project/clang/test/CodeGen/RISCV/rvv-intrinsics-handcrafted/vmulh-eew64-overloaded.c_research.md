# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vmulh-eew64-overloaded.c

Source group: `group-005708-0a4de85fed5f`
Grouped report: `Docs/researches/groups/group-005708-0a4de85fed5f_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vmulh-eew64-overloaded.c`
Purpose: positive IRGen coverage for overloaded signed high-half multiply on 64-bit element vectors, using the generic `__riscv_vmulh` interface. Important symbols/config: requires full `+v` because EEW=64 forms are not available under `zve`; checks `{vv,vx}` and masked variants across `i64m1/m2/m4/m8`, with masked lowering carrying tail policy immediate `3`. Dependencies/integration: validates overload resolution plus lowering to `llvm.riscv.vmulh*` intrinsics. Risks/study notes: comments explicitly document the feature split between `+v` and `zve`, which is the key integration rule here.
