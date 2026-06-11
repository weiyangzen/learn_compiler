# Research: sources/llvm-project/llvm/include/llvm/ABI/IRTypeMapper.h

Source group: `group-006149-3ba83ecd20c5`
Grouped report: `Docs/researches/groups/group-006149-3ba83ecd20c5_research.md`

## `sources/llvm-project/llvm/include/llvm/ABI/IRTypeMapper.h`
- Purpose: maps ABI library type representations (`llvm::abi::Type`) back into LLVM IR `llvm::Type`.
- Important symbols: `IRTypeMapper`, `convertType`, per-kind helpers for arrays/vectors/records/complex/member pointers, cache management via `clearCache`, and struct/padding construction helpers.
- Dependencies/integration: depends on `llvm/ABI/Types.h`, `DenseMap`, and forward-declared IR context/layout types; it is the bridge between ABI classification results and actual IR-building types.
- Risks/study notes: the type cache is keyed by ABI type pointer identity, so the lifetime/stability of `abi::Type` instances matters. Record reconstruction needs `DataLayout`, making padding and alignment-sensitive behavior central.
