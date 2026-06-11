# Research: sources/llvm-project/llvm/include/llvm/Object/StackMapParser.h

Source group: `group-006225-a593dc9a1d0b`
Grouped report: `Docs/researches/groups/group-006225-a593dc9a1d0b_research.md`

## `sources/llvm-project/llvm/include/llvm/Object/StackMapParser.h`
- Purpose: header-only parser for LLVM stackmap version 3 sections.
- Important symbols: `StackMapParser<Endianness>` and its nested accessors `FunctionAccessor`, `ConstantAccessor`, `LocationAccessor`, `LiveOutAccessor`, `RecordAccessor`; `validateHeader`; iterator ranges over functions, constants, records, locations, and live-outs.
- Dependencies/integration: uses raw `ArrayRef<uint8_t>` plus endian helpers; no `ObjectFile` dependency beyond error creation in header validation, so it is a pure binary-section parser reusable across containers.
- Risks/study notes: parsing is offset-based and assumes the section is already in the latest supported format; only version 3 is accepted. Record sizing depends on alignment/padding rules, so offset arithmetic is the area most likely to break on malformed input.
