# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/EPCGenericDylibManager.h

Source group: `group-006192-45a0cc750acb`
Grouped report: `Docs/researches/groups/group-006192-45a0cc750acb_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/EPCGenericDylibManager.h`
- Purpose: `DylibManager` implementation that performs remote dylib loading / symbol lookup by calling executor-side wrapper functions through `ExecutorProcessControl` (EPC). It is explicitly the generic, slower-but-portable fallback for new EPC implementations.
- Important symbols: `SymbolAddrs { Instance, Open, Resolve }`, `CreateWithDefaultBootstrapSymbols`, synchronous `open` / `lookup` wrappers, async `lookupAsync`, and the `DylibManager` overrides `loadDylib` / `lookupSymbolsAsync`.
- Dependencies / integration: builds on `ExecutorProcessControl`, `DylibManager`, shared SPS/remote lookup types, and bootstrap symbols from the executor. The sync lookup helpers are thin adapters over async APIs using `std::promise`.
- Risks / study notes: correctness depends on executor bootstrap symbols matching the expected ABI/SPS signatures; the blocking wrappers can deadlock or add latency if callback dispatching is misconfigured. The header shows no caching or batching beyond the supplied lookup set.
