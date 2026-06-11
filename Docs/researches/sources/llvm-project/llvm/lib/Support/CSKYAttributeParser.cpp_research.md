# Research: sources/llvm-project/llvm/lib/Support/CSKYAttributeParser.cpp

Source group: `group-006385-95b9accc4521`
Grouped report: `Docs/researches/groups/group-006385-95b9accc4521_research.md`

## `sources/llvm-project/llvm/lib/Support/CSKYAttributeParser.cpp`
- Purpose: parses and pretty-prints CSKY ELF attributes.
- Important symbols/config: static `displayRoutines[]` maps attribute tags to parser/display member functions; `handler` dispatches by tag; specialized handlers decode DSP/VDSP/FPU enums and `fpuHardFP` bitmasks.
- Dependencies: `CSKYAttrs` tag constants, `ELFCompactAttrParser` helpers like `stringAttribute`, `integerAttribute`, `parseStringAttribute`, plus `de.getULEB128(cursor)`.
- Integration role: target-specific extension of the generic ELF compact attribute parser.
- Risks: unknown `fpuHardFP` value `0` prints an empty description and returns an error; handler dispatch is linear over the table. Parsing depends on the current extractor cursor state.
- Study notes: `fpuHardFP` describes independent Half/Single/Double support bits using `ListSeparator`.
