# Research: sources/llvm-project/llvm/lib/CodeGen/LatencyPriorityQueue.cpp

Source group: `group-006283-949bdcf704a7`
Grouped report: `Docs/researches/groups/group-006283-949bdcf704a7_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/LatencyPriorityQueue.cpp`
- Purpose: implements a scheduler priority queue that prefers nodes on long critical paths and nodes whose scheduling unlocks other nodes.
- Important symbols: `latency_sort::operator()` orders by `isScheduleHigh`, then computed latency (`getLatency`), then `getNumSolelyBlockNodes`, then node number for stability; `LatencyPriorityQueue::getSingleUnscheduledPred`, `push`, `scheduledNode`, `AdjustPriorityOfUnscheduledPreds`, `pop`, and `remove` implement queue maintenance.
- Dependencies: relies on `SUnit`, `SDep`, and `ScheduleDAG` scheduling infrastructure.
- Integration role: one concrete `SchedulingPriorityQueue` strategy for top-down instruction scheduling, tuned to reduce critical-path length while modestly considering immediate unlock potential.
- Behavior detail: `push()` precomputes how many successor nodes this SUnit solely blocks; `scheduledNode()` triggers reprioritization of successors’ unique remaining predecessors.
- Risks: queue operations are linear scans over `std::vector<SUnit*>`, so this is simple rather than asymptotically optimal; scheduling quality hinges on latency/blocking metrics supplied elsewhere.
- Study notes: the heuristic layering is explicit and short. This is a good entry point for understanding classic LLVM machine-scheduler priority selection.
