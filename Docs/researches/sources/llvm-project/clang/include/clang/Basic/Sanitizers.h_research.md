# Research: sources/llvm-project/clang/include/clang/Basic/Sanitizers.h

Source group: `group-004793-913962f75d3c`
Grouped report: `Docs/researches/groups/group-004793-913962f75d3c_research.md`

## `sources/llvm-project/clang/include/clang/Basic/Sanitizers.h`
- Purpose: implements the sanitizer bitmask model. `SanitizerMask` stores up to 128 bits in two `uint64_t`s; `SanitizerKind` materializes masks from `Sanitizers.def`; `SanitizerSet` and `SanitizerMaskCutoffs` provide mutation/serialization-friendly wrappers.
- Dependencies/integration/risk: depends on LLVM hashing plus ASan option enums from `AddressSanitizerOptions.h`. Integration role is central: command-line parsing, frontend options, and downstream instrumentation all share these masks. Risk points are explicit assumptions that `kNumElem == 2`, group expansion semantics, power-of-two assertions for single-sanitizer operations, and parser/serializer consistency.
