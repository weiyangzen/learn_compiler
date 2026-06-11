# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/SCCPSolver.h

Source group: `group-006247-7a5b6a7e3f2a`
Grouped report: `Docs/researches/groups/group-006247-7a5b6a7e3f2a_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/SCCPSolver.h`
Purpose: public interface for LLVM’s sparse conditional constant propagation engine, also shared with function specialization. Important symbols: `ArgInfo` and the large `SCCPSolver` API for block executability, lattice queries/reset, tracked functions/globals, solving loops, simplification hooks, edge feasibility, attribute inference, and constant replacement. Dependencies are deep: `ValueLatticeElement`, `PredicateInfo`, `DomTreeUpdater`, `TargetLibraryInfo`, `DataLayout`, `LLVMContext`, and many IR entities. Risk/study note: the solver interface is stateful and multi-purpose; callers must keep track of whether they are using it intraprocedurally, interprocedurally, or for specialization, because APIs like tracked globals/functions materially change behavior.
