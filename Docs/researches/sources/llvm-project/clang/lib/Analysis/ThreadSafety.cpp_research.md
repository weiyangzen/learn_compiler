# Research: sources/llvm-project/clang/lib/Analysis/ThreadSafety.cpp

Source group: `group-004848-71869d561778`
Grouped report: `Docs/researches/groups/group-004848-71869d561778_research.md`

## `sources/llvm-project/clang/lib/Analysis/ThreadSafety.cpp`
- Purpose: implements intra-procedural thread-safety analysis over the CFG, tracking capabilities/locks and diagnosing missing locks, double locks, bad unlocks, and inconsistent lock state across control flow.
- Important symbols: `FactEntry` hierarchy (`LockableFactEntry`, `ScopedLockableFactEntry`), compact `FactSet`/`FactManager`, `BeforeSet` for `acquired_before/after`, SSA-lite `LocalVariableMap`, `ThreadSafetyAnalyzer`, and `BuildLockset`.
- Dependencies: thread-safety attribute classes, CFG/PostOrderCFGView, thread-safety expression builder (`SExprBuilder`), many AST node kinds, LLVM allocators/containers.
- Integration role: seeds entry locksets from function/parameter attrs, walks blocks in CFG order, applies call/statement effects, handles trylock edges, and compares merged/exit locksets through `ThreadSafetyHandler`.
- Risks: constructors and destructors are skipped entirely; local-variable tracking only models trivial locals plus heuristic invalidation on calls; join/intersection intentionally loses precision; scoped-lock tracking depends on placeholder-to-object mapping across construction/temporary cleanup paths; trylock discovery is syntax/CFG-shape sensitive.
- Study notes: the analysis has three major layers: capability expression extraction from attrs, CFG dataflow over `FactSet`s, and statement/call visitation that updates lock state and access checks. Negative capabilities, reentrancy depth, and managed scoped locks are the main nontrivial extensions beyond a simple lockset model.
