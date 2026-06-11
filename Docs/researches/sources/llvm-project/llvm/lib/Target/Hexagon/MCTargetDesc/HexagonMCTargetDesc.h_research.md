# Research: sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonMCTargetDesc.h

Source group: `group-006518-b7bbf3b33fd2`
Grouped report: `Docs/researches/groups/group-006518-b7bbf3b33fd2_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonMCTargetDesc.h`
- Purpose: shared Hexagon MC constants, forward declarations, generated enum inclusion, and public subtarget/creator APIs.
- Important symbols/config: packet sizing constants (`HEXAGON_PACKET_SIZE`, `HEXAGON_PACKET_INNER_SIZE`, `HEXAGON_PRESHUFFLE_PACKET_SIZE`), ABI constants (`Hexagon_POINTER_SIZE`, `HEXAGON_GOT_SYM_NAME`), exported globals `HexagonDisableCompound/Duplex`, and `Hexagon_MC` helpers.
- Dependencies/integration: included across Hexagon MC code; generated register/instruction/subtarget enums are pulled in here and underpin opcode/register use everywhere else.
- Risks/study notes: these constants are effectively ABI/compiler-contract values; changing them would ripple through packetization, encoders, asm printer, and shuffler logic.
