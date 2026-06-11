# Research: sources/llvm-project/clang/test/SemaOpenACC/combined-construct-worker-clause.cpp

Source group: `group-006087-918c5576f2c6`
Grouped report: `Docs/researches/groups/group-006087-918c5576f2c6_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/combined-construct-worker-clause.cpp`
Purpose: semantic checks for `worker` clause arity, construct-specific arguments, `num_workers` conflicts, and nested-region restrictions. Important symbols/config: template `TemplUses<I>`, allowed bare `worker` on `parallel/serial`, numeric forms only on `kernels`, interaction with enclosing `kernels num_workers`, and nested `loop gang, worker, vector` diagnostics. Dependencies/integration: exercises clause grammar, cross-clause exclusivity, and loop-region nesting policy. Risks/study notes: useful for understanding that some conflicts are inherited from an enclosing `kernels loop`, not just the immediate pragma.
