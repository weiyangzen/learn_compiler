# Research: sources/llvm-project/llvm/include/llvm/CodeGen/PBQP/ReductionRules.h

Source group: `group-006177-07a027578930`
Grouped report: `Docs/researches/groups/group-006177-07a027578930_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/PBQP/ReductionRules.h`
- Purpose: PBQP graph reduction primitives and final backpropagation solver step.
- Important symbols: `applyR1`, `applyR2`, debug-only `hasRegisterOptions`, and `backpropagate`.
- Dependencies: PBQP `Graph`, `Math`, `Solution`, graph metadata for debug assertions.
- Integration role: reusable solver mechanics for degree-1/degree-2 reductions and reconstructing a solution from a reduction stack.
- Risks: `applyR2` dynamically allocates transposed matrices in one branch and manually deletes them; reductions mutate graph costs/destructure connectivity, so callers must manage ordering and graph-state assumptions.
- Study notes: these are textbook PBQP reductions expressed directly over graph/matrix APIs; `backpropagate` is greedy over the reduced graph plus already-selected neighbors.
