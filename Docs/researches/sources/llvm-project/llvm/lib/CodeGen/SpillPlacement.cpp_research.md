# Research: sources/llvm-project/llvm/lib/CodeGen/SpillPlacement.cpp

Source group: `group-006312-6fb76c0ee65c`
Grouped report: `Docs/researches/groups/group-006312-6fb76c0ee65c_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/SpillPlacement.cpp`
Purpose: analyzes where a spilled value should stay in registers vs stack across CFG edge bundles using a Hopfield-network-style optimization.

Important symbols/config:
- `SpillPlacement::Node`: per-edge-bundle state with positive/negative bias, discrete output `Value ∈ {-1,0,1}`, weighted links to transparent bundles, and `mustSpill` logic.
- `setThreshold`: derives dead-zone threshold from entry frequency.
- `activate`: initializes active bundles; applies small negative bias to huge bundles to curb compile-time blowups.
- `addConstraints`, `addPrefSpill`, `addLinks`: build the optimization problem from per-block border constraints and transparent links.
- `scanActiveBundles`, `iterate`, `finish`: initialize, relax until stable or iteration cap, then write preferred-register bundles back into a `BitVector`.

Dependencies/integration:
- Requires `EdgeBundles` and `MachineBlockFrequencyInfo`.
- Provided as legacy wrapper and new-PM analysis; consumers query/result-copy the `SpillPlacement` object.

Risks:
- Converges only to a local minimum, not guaranteed global optimum.
- Large-bundle bias intentionally distorts the pure objective for compile-time reasons.
- `finish` reports `Perfect` only if every active node prefers register; callers must understand that stack choices can still be the intended optimum.

Study notes:
- The implementation encodes spill placement as binary-ish energy minimization, not as classic graph coloring.
- `Node::update` contains the practical decision rule: compare accumulated spill vs register support with a threshold dead zone.
- “Transparent” blocks become weighted links, while preference-bearing borders become node bias.
