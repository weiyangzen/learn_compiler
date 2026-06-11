# Research: sources/llvm-project/llvm/include/llvm/Support/ARMAttributeParser.h

Source group: `group-006230-19dfafd197bb`
Grouped report: `Docs/researches/groups/group-006230-19dfafd197bb_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/ARMAttributeParser.h`
Purpose: declares the ARM ELF attribute parser and its tag-specific handlers.

Important symbols/configuration: `ARMAttributeParser` subclasses `ELFCompactAttrParser`; `DisplayHandler` maps `ARMBuildAttrs::AttrType` to handler member functions; numerous private handler methods exist for ARM/Thumb ISA, FP ABI, PCS, PAC/BTI, compatibility, and other AEABI tags. Constructors initialize the parser with ARM attribute tags and vendor `"aeabi"`.

Dependencies: `ARMBuildAttributes.h`, `StringRef`, `ELFAttrParserCompact.h`, `Error.h`.

Integration role: support-layer parser/printer for ARM build attributes in object tooling.

Risks: dispatch is table-driven via `displayRoutines[]`, so omissions or mismatches in that table would silently skip handler coverage depending on implementation. Error-based API is better behaved than some SandboxIR parser code, but still depends on out-of-line implementations.

Study notes: compare this to the AArch64 parser: ARM uses compact attributes and a richer handler surface per tag.
