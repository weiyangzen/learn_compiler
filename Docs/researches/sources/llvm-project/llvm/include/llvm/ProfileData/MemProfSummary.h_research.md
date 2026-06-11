# Research: sources/llvm-project/llvm/include/llvm/ProfileData/MemProfSummary.h

Source group: `group-006228-571cefc6d48c`
Grouped report: `Docs/researches/groups/group-006228-571cefc6d48c_research.md`

## `sources/llvm-project/llvm/include/llvm/ProfileData/MemProfSummary.h`
- Purpose: declares the summarized aggregate view of indexed MemProf data, including optional data-access-profile-derived statistics.
- Important symbols: immutable counts for total/cold/hot contexts and max cold/warm/hot sizes; `NumSummaryFields = 6` for serialization compatibility; `printSummaryYaml`, `write`, `deserialize`, `buildDataAccessSummary`.
- Dependencies/config: uses `DataAccessProf.h`, `InstrProf.h`, and `ProfOStream`; comment explicitly notes summary field count enables limited backward/forward compatibility without bumping indexed version.
- Integration role: emitted into indexed memprof payloads and consumed by tools needing whole-profile summary metrics.
- Risks: only some fields are serialized per current contract; data-access summary is currently built post hoc rather than serialized directly, so behavior may depend on available side data.
- Study notes: the compatibility strategy around `NumSummaryFields` is the main design point.
