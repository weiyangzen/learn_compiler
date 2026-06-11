# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonIICHVX.td

Source group: `group-006509-b1e2ad9f18a9`
Grouped report: `Docs/researches/groups/group-006509-b1e2ad9f18a9_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonIICHVX.td`
- Purpose: TableGen itinerary definitions for HVX instruction classes used by scheduling/resource modeling.
- Important symbols/config: defines itinerary classes `CVI_GATHER_PSEUDO` and `CVI_VA`; `HVXItin` wraps `HVXItin_list` containing `InstrItinData` entries with stage/resource usage and forwarding latencies.
- Core logic: `CVI_VA` consumes one scalar slot plus one HVX execution resource cluster and advertises `[9,7,7,7]` latencies with `HVX_FWD` forwarding. `CVI_GATHER_PSEUDO` intentionally models gather pseudos with four stages, using `SLOT0`, `SLOT1`, `CVI_ST`, and `CVI_MPY01/CVI_XLSHF`.
- Dependencies: relies on resource names and itinerary classes defined elsewhere in Hexagon schedule descriptions; emitted data feeds the DFA packetizer / scheduler tables.
- Integration role: scheduling metadata, not executable code; it shapes packet/resource legality for HVX ops and gather pseudos after instruction selection.
- Risks: comment notes a deliberate modeling compromise: `CVI_LD` is omitted to avoid exceeding `MaxResTerms`. That keeps tables simpler but means gather pseudos are only approximately modeled.
- Study notes: this file is small but important for understanding why scheduler behavior may not line up perfectly with real gather load pressure.
