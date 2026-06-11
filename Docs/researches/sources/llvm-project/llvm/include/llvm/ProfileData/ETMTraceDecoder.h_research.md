# Research: sources/llvm-project/llvm/include/llvm/ProfileData/ETMTraceDecoder.h

Source group: `group-006227-a33395c1e631`
Grouped report: `Docs/researches/groups/group-006227-a33395c1e631_research.md`

## `sources/llvm-project/llvm/include/llvm/ProfileData/ETMTraceDecoder.h`

- Purpose: declares an abstract decoder interface for ETM trace streams that turns raw trace bytes into instruction ranges.
- Important symbols/config:
  - `ETMDecoder::create(...)` factory keyed by `object::Binary`, `Triple`, and optional `TraceID`.
  - Nested callback interface `Callback::processInstructionRange(uint64_t Start, uint64_t End)`.
  - `processTrace(ArrayRef<uint8_t>, Callback&)`.
- Dependencies: relies on target triple, object binary abstraction, `Expected`, and `Error`.
- Integration role: provides a pluggable trace-decoding surface for profile or execution-trace consumers without exposing decoder implementation details in the header.
- Risks: interface is intentionally minimal; correctness depends entirely on backend-specific implementations not shown here, especially target/trace-ID matching.
- Study notes: this file is a pure abstraction boundary.
