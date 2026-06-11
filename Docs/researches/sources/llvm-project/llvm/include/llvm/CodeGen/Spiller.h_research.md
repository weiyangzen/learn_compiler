# Research: sources/llvm-project/llvm/include/llvm/CodeGen/Spiller.h

Source group: `group-006180-d8188db5afd5`
Grouped report: `Docs/researches/groups/group-006180-d8188db5afd5_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/Spiller.h`
- Purpose: abstract interface for spilling/rematerialization engines used by register allocation.
- Important symbols: pure-virtual `spill(LiveRangeEdit&, AllocationOrder*)`, `getSpilledRegs()`, `getReplacedRegs()`, optional `postOptimization()`, and factory `createInlineSpiller(...)`.
- Dependencies: live interval infrastructure (`LiveIntervals`, `LiveStacks`, `LiveRegMatrix`, `LiveRangeEdit`), dominance, block frequency, and `VirtRegMap`.
- Integration role: isolates spill policy/implementation from the allocator. The provided factory creates an inline spiller that inserts code immediately rather than deferring via `VirtRegMap`.
- Risks: implementations must preserve all liveness/stack invariants across several analyses simultaneously. `RequiredAnalyses` makes those dependencies explicit.
