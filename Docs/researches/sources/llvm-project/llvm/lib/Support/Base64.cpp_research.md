# Research: sources/llvm-project/llvm/lib/Support/Base64.cpp

Source group: `group-006385-95b9accc4521`
Grouped report: `Docs/researches/groups/group-006385-95b9accc4521_research.md`

## `sources/llvm-project/llvm/lib/Support/Base64.cpp`
- Purpose: decodes Base64 text into raw bytes.
- Important symbols/config: `decodeBase64Byte` uses a fixed 7-bit ASCII decode table; `decodeBase64` validates length, validates placement of `=`, decodes 4 input chars into 3 output bytes, then trims padding bytes.
- Dependencies: `llvm::Error`, `StringRef`, `createStringError`.
- Integration role: low-level support utility for consumers needing Base64 decoding without external deps.
- Risks: strictly rejects non-multiple-of-4 inputs and any whitespace; this is RFC-style strict decoding, not forgiving decoder behavior. `=` is mapped through the decode table as `0`, so correctness depends on the explicit padding validation around it.
- Study notes: the implementation is table-driven and branch-light; invalid-byte reports include byte value and index.
