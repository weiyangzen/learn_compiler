# Research: sources/llvm-project/llvm/lib/Support/AllocToken.cpp

Source group: `group-006380-356297037217`
Grouped report: `Docs/researches/groups/group-006380-356297037217_research.md`

## `sources/llvm-project/llvm/lib/Support/AllocToken.cpp`
- Purpose: defines alloc-token modes and computes stateless allocation token IDs.
- Important symbols: `getAllocTokenModeFromString`, `getAllocTokenModeAsString`, internal `getStableHash`, and `getAllocToken`. Stateless modes implemented here are `TypeHash` and `TypeHashPointerSplit`; `Increment` and `Random` intentionally return `std::nullopt`.
- Dependencies/configuration: uses `StringSwitch`, `SipHash` via `getStableSipHash`, `AllocToken.h`, and `llvm_unreachable`.
- Integration role: shared support for allocation-token instrumentation/configuration, especially where deterministic token assignment is needed from metadata alone.
- Risks: hash-based schemes can collide by design; `TypeHashPointerSplit` assumes splitting the token space in half is acceptable and behaves a little oddly for odd `MaxTokens`. `MaxTokens` must be nonzero.
- Study notes: the code is intentionally small; the main semantic distinction is between stateful vs pure-function token modes.
