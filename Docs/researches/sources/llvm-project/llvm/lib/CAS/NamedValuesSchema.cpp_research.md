# Research: sources/llvm-project/llvm/lib/CAS/NamedValuesSchema.cpp

Source group: `group-006267-c8e06fb66885`
Grouped report: `Docs/researches/groups/group-006267-c8e06fb66885_research.md`

## `sources/llvm-project/llvm/lib/CAS/NamedValuesSchema.cpp`
- Purpose: implements a CAS schema for ordered name-to-object-reference mappings.
- Important symbols: `NamedValuesSchema::create()`, `isNode()`, `construct()`, `forEachEntry()`, `lookupEntry()`, `NamedValuesProxy::getName()`, and `Builder`.
- Dependencies/integration: schema identity is an object whose contents equal `SchemaName`; actual nodes store that kind object as first reference, remaining references as payload objects, and a little-endian string-offset table in data.
- Risks: `construct()` requires unique names after stable sorting; duplicate detection is strict. `lookupEntry()` assumes sorted names and uses binary search only above a small threshold.
- Study notes: the format is compact: refs carry values, blob data carries concatenated names plus offset table.
