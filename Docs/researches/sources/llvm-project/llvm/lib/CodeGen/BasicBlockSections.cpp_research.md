# Research: sources/llvm-project/llvm/lib/CodeGen/BasicBlockSections.cpp

Source group: `group-006274-0eeea2220f69`
Grouped report: `Docs/researches/groups/group-006274-0eeea2220f69_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/BasicBlockSections.cpp`
- **Purpose:** Assigns machine basic blocks to per-cluster/per-block sections for `-fbasic-block-sections=*`, reorders blocks accordingly, fixes branch structure, and optionally prepares BB address map emission.
- **Core flow:** `handleBBSections` chooses cluster info, assigns section IDs, sorts blocks, updates branches, and avoids EH landing-pad zero-offset issues. `handleBBAddrMap` renumbers blocks for address-map emission after final layout.
- **Cluster sources:** In `BasicBlockSection::List` mode, cluster info comes either from `BasicBlockMatchingAndInference` via `createBBClusterInfoForFunction` or directly from `BasicBlockSectionsProfileReaderWrapperPass`. The inference-backed path uses block/edge weights plus `computeExtTspLayout` to form one hot cluster ordered by estimated layout benefit.
- **Important helpers/config:** `BBSectionsColdTextPrefix` controls cold text section naming; `BBSectionsDetectSourceDrift` enables `hasInstrProfHashMismatch`. `assignSections`, `sortBasicBlocksAndUpdateBranches`, `updateBranches`, and `avoidZeroOffsetLandingPad` are the main transformation helpers.
- **Dependencies/integration:** Consumes profile reader output, optionally inferred weights, and target hooks from `TargetInstrInfo`. It preserves analyses and is downstream of cloning/matching-style preparation passes.
- **Behavioral edges/risks:** In list mode, source-drift hash mismatch disables the optimization entirely. Exception pads may be forced into a dedicated section if they would otherwise split across clusters. Branch optimization is deliberately disabled at section boundaries because the linker may reorder cluster sections, so explicit fallthroughs and long-range semantics matter more than local compactness.
- **Study notes:** Separate the concerns into “which section each block gets” and “how machine CFG/terminators must change once layout is no longer contiguous.” The one-hot-cluster logic in `createBBClusterInfoForFunction` is intentionally limited; comments explicitly note missing multi-cluster/path-cloning integration.
