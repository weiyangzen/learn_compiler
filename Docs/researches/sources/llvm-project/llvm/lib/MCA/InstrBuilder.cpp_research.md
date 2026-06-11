# Research: sources/llvm-project/llvm/lib/MCA/InstrBuilder.cpp

Source group: `group-006364-e5544c64c505`
Grouped report: `Docs/researches/groups/group-006364-e5544c64c505_research.md`

## `sources/llvm-project/llvm/lib/MCA/InstrBuilder.cpp`
- Purpose: translates `MCInst` plus scheduling metadata into reusable `InstrDesc` objects and concrete `Instruction` instances.
- Important symbols: `initializeUsedResources`, `computeMaxLatency`, `verifyOperands`, `populateWrites`, `populateReads`, `getVariantSchedClassID`, `createInstrDescImpl`, `getOrCreateInstrDesc`, `createInstruction`, `hashMCInst`.
- Dependencies/integration: consumes `MCSubtargetInfo`, `MCInstrInfo`, `MCRegisterInfo`, `MCInstrAnalysis`, and `InstrumentManager`. Produces descriptors that drive every downstream unit.
- Risks/study notes: several operand-order assumptions are explicitly documented and target-sensitive. Resource derivation mirrors TableGen expansion logic, including super-resource correction and partially overlapping groups. Descriptor caching differs for recyclable `(opcode, schedclass)` instructions vs. variant/variadic hashed instances. Calls/returns are intentionally approximated.
