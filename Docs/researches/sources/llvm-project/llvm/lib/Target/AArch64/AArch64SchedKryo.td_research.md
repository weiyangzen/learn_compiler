# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedKryo.td

Source group: `group-006414-eaf3aed2c368`
Grouped report: `Docs/researches/groups/group-006414-eaf3aed2c368_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedKryo.td`
- Purpose: top-level Qualcomm Kryo scheduling model with coarse default timings and an included detail refinement layer.
- Important symbols/configuration: `KryoModel` sets `IssueWidth = 5`, `MicroOpBufferSize = 128`, `LoadLatency = 4`, `MispredictPenalty = 14`, `LoopMicroOpBufferSize = 16`, `CompleteModel = 1`, disables SVE/PA/SME and `HasMTE/HasCSSC/HasMOPS/HasMOPS_GO`, and disables full overlap checking with `FullInstRWOverlapCheck = 0`.
- Important symbols/configuration: resource model is simpler than Falkor/Exynos: integer issue groups `KryoUnitX`, `KryoUnitY`, `KryoUnitXY` built from `XA/XB/YA/YB`, plus load/store groups `KryoUnitLS` from `LSA/LSB`.
- Dependencies: includes `AArch64SchedKryoDetails.td`; uses target-wide scheduler names such as `WriteI`, `WriteLD`, `WriteFDiv`, `WriteVST`, `ReadIMA`, `WriteLDHi`, `WriteAtomic`.
- Integration role: provides a baseline coarse model with explicit `WriteRes` for generic AArch64 classes, sets `WriteAtomic` unsupported, leaves all read forwarding neutral (`ReadAdvance = 0`), maps `COPY` to `WriteI`, and then imports the refined instruction-level schedule file.
- Risks: coarse latencies are broad approximations and some comments note fragmented uop accounting and special spreadsheet assumptions; the file explicitly says no forwarding logic is modeled here, so accuracy depends on the included detail mappings; unsupported atomics mean no fallback schedule exists for that category at this layer.
- Study notes: treat this as the contract between generic AArch64 scheduler classes and Kryo-specific refinements. The comments around issue width and fragmented uops matter because later detail entries sometimes use `NumMicroOps` in ways that do not match naive issue-queue intuition.
