# Research: sources/llvm-project/llvm/lib/CodeGen/InlineSpiller.cpp

Source group: `group-006283-949bdcf704a7`
Grouped report: `Docs/researches/groups/group-006283-949bdcf704a7_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/InlineSpiller.cpp`
- Purpose: implements LLVM’s inline register spiller, rewriting `MachineFunction` directly to insert reloads/spills, try rematerialization, fold stack traffic into instructions, and post-optimize spills by hoisting/merging them.
- Important symbols: `InlineSpiller` owns per-spill state (`Edit`, `StackInt`, `StackSlot`, `Original`, `RegsToSpill`, `SnippetCopies`, `UsedValues`, `DeadDefs`); `HoistSpillHelper` tracks `MergeableSpills`, copied original intervals per stack slot, sibling vregs, and performs dominator/tree-frequency-guided spill hoisting. `RestrictStatepointRemat` gates conservative remat around `STATEPOINT`.
- Key logic: `collectRegsToSpill()` recognizes “snippet” siblings; `reMaterializeAll()`/`reMaterializeFor()` replace reloads with remats or folded loads when possible; `spillAroundUses()` rewrites uses/defs, coalesces existing stack ops, folds memory operands, inserts reload/spill instructions; `spillAll()` assigns stack slots, updates `LiveStacks`, removes dead defs/snippet copies; `postOptimization()` delegates to `hoistAllSpills()`.
- Dependencies: tightly coupled to `LiveIntervals`, `LiveRangeEdit`, `LiveStacks`, `VirtRegMap`, `LiveRegMatrix`, `MachineDominatorTree`, `MachineBlockFrequencyInfo`, `TargetInstrInfo`, `TargetRegisterInfo`, and statepoint helpers. Many operations update `LIS` maps immediately after MI mutation.
- Integration role: core of register allocation spill codegen via `createInlineSpiller`; also acts as a `LiveRangeEdit::Delegate` so hoisting/cloning can preserve physreg/stackslot assignment and clean `LiveRegMatrix`.
- Risks: correctness depends on exact slot-index maintenance, bundle handling, tied operands, subrange liveness, and stackslot/value equivalence assumptions; hoisting uses copied original intervals because originals may be deleted, so stale reasoning would be dangerous if updates are missed.
- Study notes: pay attention to the three optimization layers: snippet detection, rematerialization/folding, then frequency-based spill hoisting. The statistics counters reflect intended performance-sensitive behavior and are useful breadcrumbs for understanding pass outcomes.
