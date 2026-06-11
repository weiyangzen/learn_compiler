# Research: sources/llvm-project/llvm/include/llvm/Analysis/InteractiveModelRunner.h

Source group: `group-006159-3db8503101fc`
Grouped report: `Docs/researches/groups/group-006159-3db8503101fc_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/InteractiveModelRunner.h`
- Purpose: ML model runner that exchanges observations/advice with an external process, effectively turning LLVM into a “gym” client.
- Important symbols: `InteractiveModelRunner`, constructor parameters for input specs, advice spec, outbound/inbound pipe names; overrides `switchContext`, destructor, and private `evaluateUntyped`.
- Dependencies: `MLModelRunner`, `TensorSpec`, `TrainingLogger`, system error handling, file descriptors.
- Integration role: runtime bridge for external decision-makers controlling compiler choices through logged tensor observations and binary advice responses.
- Risks: protocol correctness is delegated to the external host; malformed or short replies can block the compiler. Pipe open order matters to avoid deadlock, and binary shape must match `OutputSpec`.
- Study notes: the logger format intentionally mirrors training logs without reward capture, so offline training and online advice share schema.
