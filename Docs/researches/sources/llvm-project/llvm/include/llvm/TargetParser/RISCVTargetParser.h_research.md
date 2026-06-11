# Research: sources/llvm-project/llvm/include/llvm/TargetParser/RISCVTargetParser.h

Source group: `group-006242-48da60754e7d`
Grouped report: `Docs/researches/groups/group-006242-48da60754e7d_research.md`

## `sources/llvm-project/llvm/include/llvm/TargetParser/RISCVTargetParser.h`
Purpose/role: public RISC-V CPU/tune parser plus vector-type encoding helpers. Important symbols/configuration: `CPUModel`/`CPUInfo` describe named processors and hardware IDs; parser APIs include `getFeaturesForCPU`, `parseCPU`, `parseTuneCPU`, `getMArchFromMcpu`, `fillValidCPUArchList`, tune-feature parsing, and CPU-model mapping. Dependencies/integration: shares the namespace with `RISCVVType`, which exposes ISA-encoding helpers such as `encodeVTYPE`, `decodeVLMUL`, `encodeSEW`, `printVType`, and IME-specific field encoders; this header bridges frontend option parsing and low-level vector immediate encoding logic. Risks/study notes: it combines two concerns, CPU database lookup and binary encoding rules, so changes can affect both user-facing diagnostics and assembler/codegen correctness; many helpers assert on invalid inputs, meaning callers must validate before encoding.
