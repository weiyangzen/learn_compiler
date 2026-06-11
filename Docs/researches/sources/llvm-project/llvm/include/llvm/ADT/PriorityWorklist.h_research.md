# Research: sources/llvm-project/llvm/include/llvm/ADT/PriorityWorklist.h

Source group: `group-006153-510c2219af0a`
Grouped report: `Docs/researches/groups/group-006153-510c2219af0a_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/PriorityWorklist.h`
- Purpose: FILO worklist with deduplication plus “latest insertion wins” ordering, so re-inserting an existing item moves it to the back rather than duplicating it.
- Key pieces: vector `V` stores elements in insertion order, map `M` stores current indices, and tombstoned slots are filled with default-constructed `T()` until popped/compacted; supports single insert, bulk insert, `erase`, `erase_if`, `pop_back_val`, and a small optimized specialization.
- Dependencies / role / risks: depends on `DenseMap`, `SmallVector`, `SmallDenseMap`, and LLVM `remove_if`; fits iterative compiler passes where revisit priority should track newest discoveries. Risks: `T()` is reserved as an invalid/null sentinel and cannot be stored, tombstones can accumulate until cleanup points, comments mention reversal but no reverse API is implemented here, and cycle prevention is explicitly out of scope.
