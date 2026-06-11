# Research: sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/ScheduleDAGSDNodes.h

Source group: `group-006308-d1528c9fb372`
Grouped report: `Docs/researches/groups/group-006308-d1528c9fb372_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/ScheduleDAGSDNodes.h`
- Purpose: declares the common SDNode scheduling DAG abstraction used by all concrete SelectionDAG schedulers in this directory.
- Important symbols: `ScheduleDAGSDNodes` fields `BB`, `DAG`, `InstrItins`, `Sequence`; API points `Run`, `newSUnit`, `Clone`, `BuildSchedGraph`, `InitNumRegDefsLeft`, `computeLatency`, `computeOperandLatency`, `Schedule`, `EmitSchedule`, `VerifyScheduledSequence`, and nested `RegDefIter`.
- Dependencies: inherits from `ScheduleDAG`; includes SelectionDAG node types, machine basic blocks, SUnit infrastructure, and machine value types.
- Integration role: this header defines the contract concrete schedulers implement. It also documents key model assumptions: passive nodes are not scheduled, glued SDNodes are merged into one `SUnit`, and SDNode scheduling DAGs do not use anti/output deps.
- Risks: comments explicitly note that physical-register dependence information is not represented in the DAG and must be handled by schedulers themselves; that omission drives much of the extra complexity in the `.cpp` schedulers.
- Study notes: read this first to understand what the concrete schedulers are allowed to assume. `isPassiveNode` is especially important because it controls which SelectionDAG nodes never become `SUnit`s.
