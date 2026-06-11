# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonIICScalar.td

Source group: `group-006509-b1e2ad9f18a9`
Grouped report: `Docs/researches/groups/group-006509-b1e2ad9f18a9_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonIICScalar.td`
- Purpose: scalar and pseudo instruction itinerary definitions for Hexagon, extracted from V62 scheduling classes.
- Important symbols/config: `PseudoItin_list` covers `PSEUDO`, `PSEUDOM`, `DUPLEX`, `tc_ENDLOOP`; `ScalarItin_list` covers `LD_tc_ld_SLOT01` and `ST_tc_st_SLOT01` with explicit slot occupancy, latencies, and `Hex_FWD` forwarding.
- Dependencies: depends on itinerary class names/resource tokens defined in the broader Hexagon schedule model; consumed by generated scheduler/packetizer tables.
- Integration role: baseline scalar scheduling metadata, including explicit modeling of `ENDLOOP` as `SLOT_ENDLOOP`, which matters for hardware-loop packet legality.
- Risks: comments say these are hand-extracted and intended to be auto-generated later, so drift from the authoritative schedule source is a real maintenance risk.
- Study notes: useful companion to `HexagonHardwareLoops.cpp`; `tc_ENDLOOP` shows where hardware-loop terminators enter the scheduling model.
