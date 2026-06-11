# Research: sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/ScheduleDAGRRList.cpp

Source group: `group-006308-d1528c9fb372`
Grouped report: `Docs/researches/groups/group-006308-d1528c9fb372_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/ScheduleDAGRRList.cpp`
- Purpose: implements LLVM’s heavier bottom-up register-pressure-reduction schedulers, including `"list-burr"`, `"source"`, `"list-hybrid"`, and `"list-ilp"`.
- Important symbols/configuration: many hidden tuning flags (`disable-sched-cycles`, `disable-sched-reg-pressure`, `disable-sched-live-uses`, `disable-sched-vrcycle`, `disable-sched-physreg-join`, `disable-sched-stalls`, `disable-sched-critical-path`, `disable-sched-height`, `disable-2addr-hack`, `max-sched-reorder`, `sched-avg-ipc`). Core classes are `ScheduleDAGRRList`, `RegReductionPQBase`, and `RegReductionPriorityQueue<SF>` with sorter policies.
- Dependencies: `ScheduleDAGSDNodes`, `ScheduleHazardRecognizer`, `TargetLowering`, `TargetInstrInfo`, `TargetRegisterInfo`, topological sorting, inline asm, reg masks, and machine register classes/costs.
- Integration role: this is the main pre-RA bottom-up scheduler family. It combines latency, hazard, liveness, physreg interference, pseudo-edge insertion, backtracking, duplication, unfolding, and copy insertion into one framework.
- Risks: complexity is high and stateful. It mutates DAG edges during scheduling, relies on approximate register-pressure accounting (`NumRegDefsLeft`, representative RC costs), and has many heuristic escape hatches. Call-sequence handling uses a synthetic “CallResource” register slot, which is subtle but critical.
- Study notes: good anchors are `PickNodeToScheduleBottomUp`, `DelayForLiveRegsBottomUp`, `BacktrackBottomUp`, `PrescheduleNodesWithMultipleUses`, and `AddPseudoTwoAddrDeps`. The file is best read as three layers: scheduler loop, physreg/conflict repair, then priority-queue heuristics.
