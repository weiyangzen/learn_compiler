# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedFalkor.td

Source group: `group-006414-eaf3aed2c368`
Grouped report: `Docs/researches/groups/group-006414-eaf3aed2c368_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedFalkor.td`
- Purpose: top-level Qualcomm Falkor scheduler model that defines machine capacities and resource families, then delegates nearly all real instruction timing to an included detail file.
- Important symbols/configuration: `FalkorModel` sets `IssueWidth = 8`, `MicroOpBufferSize = 128`, `LoopMicroOpBufferSize = 16`, `LoadLatency = 3`, `MispredictPenalty = 11`, `CompleteModel = 1`, disables SVE/PA/SME and `HasMTE/HasCSSC/HasMOPS/HasMOPS_GO`, and explicitly sets `FullInstRWOverlapCheck = 0`.
- Important symbols/configuration: defines scalar resources (`FalkorUnitB/LD/SD/ST/X/Y/Z`), vector resources (`FalkorUnitVSD/VX/VY`), scalar-vector transfer units (`FalkorUnitGTOV/VTOG`), and grouping abstractions like `FalkorUnitXYZ`, `FalkorUnitXYZB`, `FalkorUnitVXVY`.
- Dependencies: includes `AArch64SchedFalkorDetails.td`; also depends on shared AArch64 scheduler names like `WriteImm`, `WriteLD`, `ReadI`, `ReadAdrBase`, `WriteAtomic`, etc.
- Integration role: acts as the shell around Falkor scheduling by defining the machine model and resource vocabulary, then marking all generic `WriteRes` entries as `Unsupported` and all generic `ReadAdvance` entries as neutral defaults so the included detail file can override with explicit `InstRW`.
- Risks: the blanket `Unsupported = 1` approach means missing coverage in the detail file would be more severe than in a fallback model; `FullInstRWOverlapCheck = 0` also signals known overlap issues are tolerated rather than resolved here.
- Study notes: this file is short but structurally important; it tells you Falkor is detail-driven, so real behavior lives in the include, while this file defines the resource alphabet and disables fallback scheduling paths.
