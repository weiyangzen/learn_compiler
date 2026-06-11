# Research: sources/llvm-project/clang/test/CodeGen/AArch64/byval-temp.c

Source group: `group-005103-af361b4d6523`
Grouped report: `Docs/researches/groups/group-005103-af361b4d6523_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/byval-temp.c`
Purpose: regression test for arm64 ABI lowering of large aggregates and oversized `_BitInt`, specifically that Clang uses temporary stack slots instead of `byval` and emits lifetime markers at higher optimization.
Important symbols/configuration: `struct large`, `pass_large`, `pass_large_BitInt`, `example`, and `example_BitInt`; `_BitInt(129)` with `-fexperimental-max-bitint-width=1024`; separate `CHECK-O0` and `CHECK-O3`.
Dependencies/integration role: validates IR generation around `alloca`, `llvm.memset`, `llvm.memcpy`, `llvm.lifetime.start/end`, `dead_on_return`, and the sign-extension/truncation path used to materialize `i129` inside `i256` storage.
Risks/study notes: the test locks down ABI-sensitive details such as alloca count/order and temporary-lifetime scoping. The `_BitInt` path is especially useful because it exposes current storage-width choices rather than abstract source semantics.
