# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonHazardRecognizer.cpp

Source group: `group-006509-b1e2ad9f18a9`
Grouped report: `Docs/researches/groups/group-006509-b1e2ad9f18a9_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonHazardRecognizer.cpp`
- Purpose: post-RA scheduler hazard recognizer for Hexagon packetization, using DFA resource tracking plus a few target-specific scheduling preferences.
- Important symbols/config: packet state lives in `PacketNum`, `UsesDotCur`, `DotCurPNum`, `UsesLoad`, `PrefVectorStoreNew`, and `RegDefs`; main overrides are `Reset`, `getHazardType`, `AdvanceCycle`, `EmitInstruction`, `ShouldPreferAnother`.
- Core logic: `getHazardType` first consults `DFAPacketizer::canReserveResources`; if a store may become `.new`, it synthesizes the `.new` opcode and rechecks resources. `EmitInstruction` tracks defs in the current packet, reserves resources, and records preferences for `.cur` consumers, avoiding multiple loads, and vector stores likely to become `.new`.
- Dependencies: depends on `HexagonInstrInfo` hooks such as `isZeroCost`, `mayBeNewStore`, `getDotNewOp`, `mayBeCurLoad`, `isHVXVec`; consumes `SUnit` successor latency/reg-dependence information from `ScheduleDAG`.
- Integration role: steers post-register-allocation instruction scheduling/packet formation so machine packets obey Hexagon resource rules while biasing toward profitable packet shapes.
- Risks: heuristics are local to one packet and intentionally approximate; `.new` viability depends on current `RegDefs`, so scheduling order matters. Temporary `MachineInstr` construction for probing resources is correct but easy to overlook when debugging performance or allocator behavior.
- Study notes: read `ShouldPreferAnother` together with `EmitInstruction`; most of the recognizer’s “profitability” behavior is encoded as packet-local state, not as hard hazards.
