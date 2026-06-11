# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonVLIWPacketizer.h

Source group: `group-006516-71c5acc15916`
Grouped report: `Docs/researches/groups/group-006516-71c5acc15916_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonVLIWPacketizer.h`
Declares `HexagonPacketizerList`, Hexagon’s specialization of `VLIWPacketizerList`, and exposes the packetizer state and helper APIs used by the `.cpp`.

Purpose:
- Header for the Hexagon DFA packetizer implementation and its Hexagon-specific packet formation/pruning logic.

Important symbols/state:
- Packet history/state: `OldPacketMIs`, `PromotedToDotNew`, `GlueAllocframeStore`, `GlueToNewValueJump`, `ChangedOffset`, `Dependence`, `FoundSequentialDependence`, `MemShufDisabled`, `IgnoreDepMIs`, stall tracking, duplex tracking, slot0-only tracking.
- Analysis handles: `MBPI`, `MLI`.
- Core overrides: `initPacketizerState`, `ignorePseudoInstruction`, `isSoloInstruction`, `isLegalToPacketizeTogether`, `isLegalToPruneDependencies`, `addToPacket`, `endPacket`, `shouldAddToPacket`.
- Hexagon-only helpers for `.cur`/`.new` promotion, call dependence, offset rewriting, constant extenders, dead/control/regmask/dual-store dependence, and stall calculation.

Dependencies/integration:
- Includes only packetizer/scheduler-facing LLVM headers; forward-declares Hexagon target classes and pass dependencies.
- Serves as the public internal interface between the pass driver and packetizer logic.

Risks/study notes:
- The number of mutable booleans reflects how much transaction-like behavior packetization needs; reading `.cpp` with these fields in mind is essential.
- `isCurifiable` is declared but not defined in the visible subset; verify whether it is unused or defined elsewhere before assuming dead API.
- This header is a good map of packetizer concerns: legality, pruning, resource reservation, offset rewriting, and performance stall avoidance.
