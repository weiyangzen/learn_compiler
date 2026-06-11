# Research: sources/llvm-project/llvm/lib/Analysis/BlockFrequencyInfoImpl.cpp

Source group: `group-006250-953ecb832da1`
Grouped report: `Docs/researches/groups/group-006250-953ecb832da1_research.md`

## `sources/llvm-project/llvm/lib/Analysis/BlockFrequencyInfoImpl.cpp`
- Purpose: core implementation for block frequency inference from CFG structure, branch weights, and loop packaging. It converts local mass propagation into final integer `BlockFrequency` values.
- Important symbols/config:
  - `BlockMass`: fixed-point probability mass wrapper with `toScaled()`, `print()`, and full/empty semantics.
  - `Distribution`: accumulates successor weights, merges duplicate targets, normalizes into 32-bit-safe weights.
  - `DitheringDistributer`: splits mass across successors with rounding error carried forward.
  - `BlockFrequencyInfoImplBase::{addToDist, distributeMass, computeLoopScale, unwrapLoops, finalizeMetrics}`: main analysis pipeline.
  - Hidden CLI flags: `check-bfi-unknown-block-queries`, `use-iterative-bfi-inference`, `iterative-bfi-max-iterations-per-block`, `iterative-bfi-precision`.
  - `IrreducibleGraph` and helpers detect/package irreducible loop SCCs and multi-header loop behavior.
- Dependencies: `BranchProbability`, `ScaledNumber`, `APInt`, `DenseMap`, `SCCIterator`, function entry-count APIs, plus loop/package state defined in the corresponding header.
- Integration role: downstream consumers query `getBlockFreq()`, floating frequencies, profile counts, and irreducible-loop header flags; this is the engine behind `BlockFrequencyAnalysis`.
- Risks:
  - Behavior is sensitive to loop simplification; file header explicitly expects simplified loops.
  - Weight normalization saturates on overflow and rounds aggressively to fit 32 bits.
  - Infinite loops use an arbitrary fallback scale, which is intentional but approximate.
  - Irreducible handling has guarded assertions for unsupported control-flow shapes.
- Study notes: follow the dataflow in order: build `Distribution` per node, classify edges as local/backedge/exit, accumulate loop backedge mass, compute loop scale from exit mass, then unwrap packaged loops and convert scaled frequencies to integers.
