# Research: sources/llvm-project/llvm/include/llvm/CodeGen/ResourcePriorityQueue.h

Source group: `group-006178-db9101afa833`
Grouped report: `Docs/researches/groups/group-006178-db9101afa833_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/ResourcePriorityQueue.h`
Defines a `SchedulingPriorityQueue` specialized for DFA/resource-aware scheduling, mainly for VLIW-style targets. Important symbols are `resource_sort`, `ResourcePriorityQueue`, resource/packet state, reg-pressure estimates, and methods like `SUSchedulingCost`, `regPressureDelta`, `isResourceAvailable`, and `reserveResources`; dependencies include `ScheduleDAG`, `DFAPacketizer`, itinerary data, SelectionDAGISel, TRI/TII/TLI. Integration role: scheduler ready-queue policy that balances latency, resource packetization, and register pressure. Risks/study notes: this is heuristic-heavy and stateful per cycle/packet, and the reg-pressure model is approximate (`ParallelLiveRanges`, `HorizontalVerticalBalance`) rather than the full `RegisterPressure` framework.
