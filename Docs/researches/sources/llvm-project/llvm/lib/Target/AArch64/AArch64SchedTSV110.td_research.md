# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedTSV110.td

Source group: `group-006419-4ac220bb51f1`
Grouped report: `Docs/researches/groups/group-006419-4ac220bb51f1_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedTSV110.td`
- Purpose: defines the Huawei `TSV110Model` scheduling model for AArch64, giving LLVM’s machine scheduler and cost heuristics per-instruction latency, issue width, resource usage, and forwarding behavior.
- Important symbols/config:
  - `TSV110Model`: `IssueWidth=4`, `MicroOpBufferSize=128`, `LoopMicroOpBufferSize=16`, `LoadLatency=4`, `MispredictPenalty=14`, `CompleteModel=1`.
  - Unsupported feature gate excludes SVE/PA/SME and also `HasMTE`, `HasCSSC`, `HasMOPS`, `HasMOPS_GO`.
  - Core resources: `TSV110UnitALU`, `TSV110UnitAB`, `TSV110UnitMDU`, `TSV110UnitFSU1/2`, `TSV110UnitLd0St`, `TSV110UnitLd1`, plus groups like `TSV110UnitLd`, `TSV110UnitF`, `TSV110UnitALUAB`.
  - Base `WriteRes`/`ReadAdvance` map generic AArch64 scheduler classes (`WriteI`, `WriteLD`, `WriteFDiv`, etc.) to TSV110 resources.
  - Large library of reusable `SchedWriteRes` aliases (`TSV110Wr_*`) plus `SchedWriteVariant` predicates (`TSV110WrISReg`, `TSV110WrIEReg`) capture shifted/extended-register special cases.
- Dependencies/integration:
  - Depends on generic scheduler classes and predicates from `AArch64Schedule.td` and target predicates like `RegShiftedPred`, `RegExtendedPred`, `ScaledIdxPred`.
  - `InstRW` mappings bind actual opcodes/regex-selected instruction families to TSV110 resource models; this is the concrete subtarget specialization consumed by TableGen-generated scheduling tables.
- Risks:
  - Heavy `instregex` coverage means correctness depends on mnemonic naming conventions; missed/overlapping patterns can silently skew scheduling.
  - `WriteAtomic` is marked unsupported, so atomic scheduling is intentionally absent here.
  - Comments note incomplete refinement for NZCV-setting ALU ops; some flag-setting instructions may be modeled approximately.
- Study notes:
  - The file is split into a generic resource vocabulary first, then massive opcode-to-resource specialization.
  - Forwarding is explicitly minimal: only multiply/accumulate gets nonzero `ReadAdvance` refinements (`ReadIMA`).
