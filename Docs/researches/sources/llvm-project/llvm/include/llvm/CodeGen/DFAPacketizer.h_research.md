# Research: sources/llvm-project/llvm/include/llvm/CodeGen/DFAPacketizer.h

Source group: `group-006169-446f08bd21a9`
Grouped report: `Docs/researches/groups/group-006169-446f08bd21a9_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/DFAPacketizer.h`
- Purpose: declares DFA-based VLIW packetization infrastructure, including DAG scheduling support, resource tracking, and packet formation APIs.
- Important symbols: `DefaultVLIWScheduler`, `DFAPacketizer`, `VLIWPacketizerList`; methods for schedule construction, mutations, resource reservation/query, packetization, dependency pruning, solo-instruction handling, and alias checks.
- Dependencies: `MachineBasicBlock`, `ScheduleDAGInstrs`, `ScheduleDAGMutation`, `Automaton<uint64_t>`, itinerary data, AA, loop info, and scheduling units.
- Integration role: reusable target-independent shell for VLIW backends to implement packetizers using generated DFA automata from scheduling descriptions.
- Risks: packet legality depends on both DFA resource state and dependence pruning hooks. Default virtuals are conservative (`isSoloInstruction` returns true, legality hooks return false), so targets must override meaningfully. Resource transcription is optional; `getUsedResources` only makes sense after enabling tracking.
- Study notes: there are two layers: `DFAPacketizer` models FU availability, while `VLIWPacketizerList` coordinates CFG-local packet construction and DAG dependence reasoning.
