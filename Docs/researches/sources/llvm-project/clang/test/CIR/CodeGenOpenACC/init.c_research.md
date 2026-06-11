# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/init.c

Source group: `group-005082-4ddadef971d8`
Grouped report: `Docs/researches/groups/group-005082-4ddadef971d8_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/init.c`
- Purpose: tests standalone `#pragma acc init` lowering and clause normalization.
- Important symbols/configuration: key op is `acc.init`; clauses covered are `device_type`, `if`, and `device_num`, with explicit checks for case-insensitive normalization such as `NVIDIA` -> `#acc.device_type<nvidia>`.
- Dependencies/integration: relies on CIR loads and conversions to produce `i1` for `if(...)` and `si32` for `device_num(...)`; also checks attribute aggregation when multiple `device_type` clauses are present.
- Risks/study notes: small file, but it anchors parser/semantic normalization rules; the main regression targets are device-type canonicalization and stable clause-to-operand ordering on `acc.init`.
