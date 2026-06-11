# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonCommonGEP.cpp

Source group: `group-006502-49c16b48b553`
Grouped report: `Docs/researches/groups/group-006502-49c16b48b553_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonCommonGEP.cpp`
- Purpose: IR-level `FunctionPass` that structurally common-subexpressions chains of `getelementptr` operations, repositions them by dominance/loop invariance, optionally separates constant-index tails, materializes new common GEPs, and deletes dead originals.
- Important symbols/config:
  - CLI toggles: `commgep-speculate`, `commgep-inv`, `commgep-const`.
  - `GepNode` represents one GEP indexing step with flags for `Root`, `Internal`, `Used`, `InBounds`, and `Pointer`; pointer nodes also carry pointee type `PTy`.
  - Major phases: `collect`, `common`, `computeNodePlacement`, `materialize`, `removeDeadCode`.
  - Equality/commoning uses node hashing plus recursive structural comparison (`node_hash`, `node_eq`) and equivalence classes.
- Dependencies:
  - Requires dominator tree, post-dominator tree, and loop info.
  - Uses LLVM IR GEP APIs, `SpecificBumpPtrAllocator`, `SetVector<Use*>`, and dead-instruction cleanup helpers.
- Integration role:
  - This is a target-specific IR optimization, not machine IR. It aims to reduce repeated address arithmetic and hoist/share GEP structure in ways favorable to Hexagon addressing/folding.
  - Placement logic balances dominance correctness, loop invariance, foldability into loads/stores, and optional speculation into preheaders/idom blocks.
- Risks:
  - The transform bails out entirely on `invoke`/`landingpad`; EH IR is intentionally unsupported.
  - Commoning/placement is structural, not cost-based; speculative hoisting can increase work on cold or rarely taken paths when enabled.
  - `separateConstantChains` may duplicate constant-index prefixes to improve local foldability, so code size vs foldability is an explicit tradeoff.
  - Correctness depends on careful handling of opaque-pointer-era type tracking through `PTy` and `Pointer` flags.
- Study notes:
  - The best mental model is “convert GEPs into a tree of index nodes, deduplicate equal prefixes, choose legal insertion blocks, then re-synthesize GEP instructions from node chains.”
  - `recalculatePlacement` and `adjustForInvariance` are the key legality/profitability routines; `fabricateGEP` is the re-materialization endpoint.
