# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedThunderX.td

Source group: `group-006419-4ac220bb51f1`
Grouped report: `Docs/researches/groups/group-006419-4ac220bb51f1_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedThunderX.td`
- Purpose: models Cavium ThunderX T8X (`T88/T81/T83`) as an in-order AArch64 core for post-RA scheduling and instruction cost estimation.
- Important symbols/config:
  - `ThunderXT8XModel`: `IssueWidth=2`, `MicroOpBufferSize=0` (in-order), `LoadLatency=3`, `MispredictPenalty=8`, `PostRAScheduler=1`, `CompleteModel=1`.
  - `FullInstRWOverlapCheck = 0` is explicitly disabled.
  - Pipeline resources all have `BufferSize=0`: `THXT8XUnitALU`, `MAC`, `Div`, `LdSt`, `Br`, `FPALU`, `FPMDS`.
  - Generic `WriteRes` map AArch64 scheduler classes onto these units; vector loads/stores get dedicated custom `SchedWriteRes` (`THXT8XWriteVLD*`, `THXT8XWriteVST*`).
  - Read timing is more detailed than many models: shifted/extended ALU operands use `SchedReadVariant` (`THXT8XReadISReg`, `THXT8XReadIEReg`) to distinguish shifted vs non-shifted operand-read timing.
- Dependencies/integration:
  - Builds on `AArch64Schedule.td` symbols like `WriteI`, `ReadISReg`, `WriteVLD`, `WriteFDiv`.
  - `InstRW` coverage here is selective: branches, vector loads/stores, and FP MAC/div/sqrt are explicitly overridden, while many other ops rely on the generic `WriteRes` class bindings.
- Risks:
  - With `FullInstRWOverlapCheck` off, conflicting or redundant `InstRW` matches are easier to miss.
  - The file states some timing is “loosely based” or needs benchmarking (`FIXME` on read advances), so precision is intentionally approximate.
  - `WriteAtomic` is marked unsupported.
- Study notes:
  - This model leans on in-order semantics: resource buffer sizes are zero, and read timing matters more because there is no OoO hiding.
  - The vector load/store specialization is the densest part and worth comparing to later ThunderX2/3 models.
