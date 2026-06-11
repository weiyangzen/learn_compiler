# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedAmpere1B.td

Source group: `group-006411-578c4e58d150`
Grouped report: `Docs/researches/groups/group-006411-578c4e58d150_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedAmpere1B.td`
- Purpose: complete scheduling model for Ampere-1B, structurally similar to Ampere-1 but with higher dispatch, lower key latencies, and added support for newer architectural features such as memory tagging and more crypto instructions.
- Core configuration: `Ampere1BModel` sets `IssueWidth=12`, `MicroOpBufferSize=208`, `LoadLatency=3`, `MispredictPenalty=10`, `LoopMicroOpBufferSize=32`, and `CompleteModel=1`. Unsupported features exclude SVE, SME, pointer authentication, and MOPS/MOPS_GO; unlike Ampere-1, MTE is not excluded and is modeled later.
- Important symbols: the resource topology mirrors Ampere-1 (`UnitA/B/BS/L/S/X/Y/Z`, `UnitAB`, `UnitXY`) but the write catalog is re-tuned with many lower-latency `Ampere1BWrite_*` records. New visible coverage includes CSSC (`ABS`, `CNT`, `CTZ`, `SMAX/SMIN`), SM3/SM4 crypto, and MTE instructions (`IRG`, `LDG`, `STG*`, `STZ*`, `SUBP`, `GMI`, `ADDG`, `SUBG`).
- Dependencies: same scheduler/TableGen infrastructure as the other files, plus predicates like `RegExtendedPred`, `IsCheapLSL`, `NoSchedPred`. It also depends on AArch64 opcode definitions for newer extensions like CSSC and MTE.
- Integration role: this file is the Ampere-1B backend binding from generic AArch64 scheduling classes to concrete execution resources. Compared with Ampere-1 it changes coarse defaults too, e.g. `WriteLD=3`, `WriteFCmp=3`, `WriteFCvt=3`, `WriteFMul=4`, `WriteFDiv=19`, `WriteSTP` using one micro-op, and `WriteLDIdx` using one micro-op.
- Risks: there is a visible policy mismatch: `PAUnsupported.F` is listed in `UnsupportedFeatures`, but pointer-auth instructions still receive `InstRW` modeling. That may be harmless shared coverage, but it is a consistency risk. Some comments still refer to “Ampere-1” rather than “Ampere-1B,” which suggests copy-forward maintenance. Regex-heavy matching remains fragile here too.
- Study notes: this file is easiest to understand as a delta from `AArch64SchedAmpere1.td`: same conceptual resource graph, but faster base timings, broader architectural coverage, and a `CompleteModel=1` stance. The MTE/CSSC sections are the most useful places to inspect when tracking Ampere-1B-specific enablement.
