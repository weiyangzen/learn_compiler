# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/R600Schedule.td

Source group: `group-006454-a85864afe46f`
Grouped report: `Docs/researches/groups/group-006454-a85864afe46f_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/R600Schedule.td`
Purpose: TableGen itinerary description for R600 VLIW4/VLIW5 scheduling resources. Important symbols: functional units `ALU_X/Y/Z/W`, `TRANS`, itinerary classes `AnyALU`, `VecALU`, `TransALU`, `XALU`, and processor itineraries `R600_VLIW5_Itin` / `R600_VLIW4_Itin`. Integration/risk: consumed by packetizer/scheduler setup and processor definitions; it encodes the existence or absence of the trans slot, so Cayman vs pre-Cayman behavior diverges here.
