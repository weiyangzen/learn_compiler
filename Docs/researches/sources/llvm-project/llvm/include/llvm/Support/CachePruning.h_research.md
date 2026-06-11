# Research: sources/llvm-project/llvm/include/llvm/Support/CachePruning.h

Source group: `group-006231-f0ab3c151219`
Grouped report: `Docs/researches/groups/group-006231-f0ab3c151219_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/CachePruning.h`
Declares cache-pruning policy data and APIs for parsing policy strings and pruning cache directories. Important pieces are `CachePruningPolicy`, `parseCachePruningPolicy`, and `pruneCache`; dependencies include `MemoryBuffer`, `Expected`, and chrono/optional. Risks are policy interaction subtleties and safety constraints: pruning deliberately ignores files not matching `llvmcache-*` to avoid catastrophic deletion of the wrong directory.
