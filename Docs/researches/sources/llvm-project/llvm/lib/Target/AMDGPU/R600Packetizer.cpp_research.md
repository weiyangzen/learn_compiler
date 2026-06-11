# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/R600Packetizer.cpp

Source group: `group-006454-a85864afe46f`
Grouped report: `Docs/researches/groups/group-006454-a85864afe46f_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/R600Packetizer.cpp`
Purpose: late machine pass that bundles R600 ALU instructions into VLIW packets, sets `last` bits, and substitutes eligible operands with previous-vector (`PV_*`/`PS`) sources. Important symbols: `R600Packetizer`, `R600PacketizerList`, legality hooks `isSoloInstruction`, `isLegalToPacketizeTogether`, packet shaping in `isBundlableWithCurrentPMI`, `getPreviousVector`, `substitutePV`, and bank-swizzle assignment; it depends on `VLIWPacketizerList`, DFAs/itineraries, `MachineLoopInfo`, and many `R600InstrInfo` packet-constraint helpers. Integration/risk: run in `addPreEmitPass` after structurization; it deletes kills / implicit-def / some `CF_ALU` pseudos first, uses architecture-specific read-port and constant-bus constraints, and has a suspicious region-walk that resets `I = MBB->begin()` before packetizing, worth reviewing carefully.
