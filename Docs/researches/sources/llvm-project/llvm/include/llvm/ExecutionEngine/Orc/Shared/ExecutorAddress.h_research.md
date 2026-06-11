# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/Shared/ExecutorAddress.h

Source group: `group-006193-18a95d7e13c3`
Grouped report: `Docs/researches/groups/group-006193-18a95d7e13c3_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/Shared/ExecutorAddress.h`
Purpose: wraps executor-process addresses in a typed value object with pointer conversion helpers, arithmetic, ranges, and SPS serialization. Important symbols/config: `ExecutorAddr`, `ExecutorAddrRange`, `defaultWrap/defaultUnwrap`, `Tag`/`Untag`, and ptrauth-aware wrappers are the key facilities. Dependencies/integration: used everywhere ORC needs address-stable ABI exchange, DenseMap keys, printing, and remote serialization. Risks/study notes: conversions are explicitly only safe for in-process JITs; pointer-auth stripping/signing is host-feature-dependent, and range helpers like `contains`/`overlaps` are foundational for memory managers.
