# Research: sources/llvm-project/llvm/lib/Analysis/InlineOrder.cpp

Source group: `group-006254-d320d4cfa0f0`
Grouped report: `Docs/researches/groups/group-006254-d320d4cfa0f0_research.md`

## `sources/llvm-project/llvm/lib/Analysis/InlineOrder.cpp`
- Purpose: provides heap-based abstractions for choosing which callsite to inline next, with pluggable priority policies.
- Configuration: `-inline-priority-mode` selects `size`, `cost`, `cost-benefit`, or `ml`; `-module-inliner-top-priority-threshold` defines the cutoff for “reduces caller size” in cost-benefit ordering.
- Priority models: `SizePriority` uses callee instruction count; `CostPriority` uses `InlineCost`; `CostBenefitPriority` first prefers caller-size reduction, then callsites carrying cost-benefit data ordered by benefit/cost ratio, then plain lower cost; `MLPriority` currently also falls back to cost.
- Main machinery: `PriorityInlineOrder<PriorityT>` stores a heap of `CallBase*` plus cached priorities. `pop_heap_adjust` lazily recomputes only the popped-front candidate and requeues it if its desirability decreased after prior inlining.
- Dependencies/integration: uses `getInlineCost` via `getInlineCostWrapper` and therefore pulls `FAM` analyses (`PSI`, `ORE`, `AssumptionCache`, `BFI`, `TLI`, `TTI`). `getInlineOrder` optionally defers to a plugin analysis factory.
- Risks/study notes: lazy recomputation only handles priority decreases, not increases, by design. Ordering quality therefore depends on this asymmetry being acceptable for module inlining. For behavior questions, compare `CostBenefitPriority::isMoreDesirable` with the cost model produced in `InlineCost.cpp`.
