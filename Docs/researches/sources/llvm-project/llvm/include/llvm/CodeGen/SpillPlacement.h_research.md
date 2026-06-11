# Research: sources/llvm-project/llvm/include/llvm/CodeGen/SpillPlacement.h

Source group: `group-006180-d8188db5afd5`
Grouped report: `Docs/researches/groups/group-006180-d8188db5afd5_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/SpillPlacement.h`
- Purpose: analysis/solver for optimal spill code placement across CFG edge bundles, used by the register allocator.
- Important symbols: `SpillPlacement`, `BorderConstraint`, `BlockConstraint`, workflow methods `prepare`, `addConstraints`, `addPrefSpill`, `addLinks`, `scanActiveBundles`, `iterate`, `finish`.
- Dependencies: `EdgeBundles`, `MachineBlockFrequencyInfo`, block frequencies, sparse sets, and a per-function precomputed node network.
- Integration role: given live-range constraints, computes which edge bundles should keep a value in a register versus spilled to stack, minimizing weighted violations by profile frequency.
- Risks: API is stateful across phases; callers must follow the prepare/add/scan/iterate/finish sequence. Results are bundle-level, not intra-block placement, so misuse can over-assume precision.
- Study note: the header reveals this is a thresholded iterative network solver, not a simple greedy heuristic.
