# Research: sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/ResourcePriorityQueue.cpp

Source group: `group-006308-d1528c9fb372`
Grouped report: `Docs/researches/groups/group-006308-d1528c9fb372_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/ResourcePriorityQueue.cpp`
- Purpose: implements a DFA/resource-aware scheduling priority queue for VLIW-oriented pre-RA scheduling. It biases instruction order to fit packet resources while still considering latency and register pressure.
- Important symbols/configuration: hidden flags `disable-dfa-sched` and `dfa-sched-reg-pressure-threshold`; core methods `initNodes`, `push`, `pop`, `isResourceAvailable`, `reserveResources`, `regPressureDelta`, `SUSchedulingCost`, `scheduledNode`.
- Dependencies: uses `CreateTargetScheduleState` from `TargetInstrInfo`, itinerary data, `TargetRegisterInfo`, `TargetLowering`, and `SUnit` DAG edges. Packet/resource tracking goes through `ResourcesModel`.
- Integration role: this is the queue implementation used by the VLIW top-down scheduler; it does not emit bundles, but it shapes the schedule so final instruction order better fits packetization constraints.
- Risks: register-pressure modeling is heuristic and local, based on counting predecessor/successor value flows rather than exact liveness. Packet legality ignores some pseudos/special opcodes, and `pop()` recomputes costs linearly over the queue. Physical-register interactions are handled only indirectly.
- Study notes: focus on the split between resource feasibility (`isResourceAvailable`/`reserveResources`) and ranking (`SUSchedulingCost`). Also note how `scheduledNode(nullptr)` is used by callers as a packet/reset marker.
