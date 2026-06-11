# Research: sources/llvm-project/llvm/lib/CodeGen/DFAPacketizer.cpp

Source group: `group-006276-61dee189d845`
Grouped report: `Docs/researches/groups/group-006276-61dee189d845_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/DFAPacketizer.cpp`
- Purpose: implements DFA-based packet formation for VLIW targets and the default scheduler scaffolding used to derive packetization legality from schedule classes and resource states.
- Important symbols: hidden flag `dfa-instr-limit`; `DFAPacketizer::{canReserveResources,reserveResources,getUsedResources}`; `DefaultVLIWScheduler`; `VLIWPacketizerList::{PacketizeMIs,endPacket,alias,addMutation}`.
- Dependencies: auto-generated schedule-class action tables (`ItinActions`) and DFA/NFA state machine `A`, machine scheduler DAGs, alias analysis, bundle utilities (`finalizeBundle`), target instruction hooks (`CreateTargetScheduleState`), and packetizer overridable policies such as `isSoloInstruction`, `ignorePseudoInstruction`, `shouldAddToPacket`, `isLegalToPacketizeTogether`, `isLegalToPruneDependencies`, and `addToPacket`.
- Integration role: packetization runs over a selected machine-basic-block region, first builds/schedules a DAG, then walks instructions in order, using the resource tracker plus dependency pruning to decide bundle boundaries and finalize bundles in-place.
- Risks: resource availability alone is insufficient; packet legality depends on target hook behavior and the MI-to-SUnit map being complete. Alias helpers conservatively return true when location/size metadata is missing, which can reduce packetization opportunities.
- Study notes: `getUsedResources` reconstructs per-instruction resource deltas from cumulative NFA paths, which is useful when reading debug dumps of finalized packets.
