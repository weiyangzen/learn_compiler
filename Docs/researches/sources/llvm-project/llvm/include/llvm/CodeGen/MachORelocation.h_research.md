# Research: sources/llvm-project/llvm/include/llvm/CodeGen/MachORelocation.h

Source group: `group-006174-b1a454626014`
Grouped report: `Docs/researches/groups/group-006174-b1a454626014_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachORelocation.h`
- Purpose: compact representation of a Mach-O relocation entry with helpers to pack fields into object-file encoding.
- Important symbols: stored relocation fields (`r_address`, `r_symbolnum`, `r_pcrel`, `r_length`, `r_extern`, `r_type`, `r_scattered`, `r_value`), `getPackedFields`, `getAddress`, `getRawAddress`.
- Dependencies/integration: ABI/binary-tooling oriented; directly models `<mach-o/reloc.h>` concepts for emission code.
- Risks/study notes: packing differs for scattered vs non-scattered relocations; address accessors intentionally expose different semantics (`r_value` vs raw section offset).
