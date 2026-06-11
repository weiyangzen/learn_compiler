# Research: sources/llvm-project/llvm/lib/CGData/StableFunctionMapRecord.cpp

Source group: `group-006268-2def6c5f0b20`
Grouped report: `Docs/researches/groups/group-006268-2def6c5f0b20_research.md`

## `sources/llvm-project/llvm/lib/CGData/StableFunctionMapRecord.cpp`
Defines the binary/YAML serialization format for `StableFunctionMap`, including a string table, sorted function entries, per-entry relative offsets to operand-hash payloads, and lazy deserialization support backed by a shared `MemoryBuffer`. Important routines are `serialize`, `deserialize`, `deserializeEntry`, `lazyDeserialize`, and YAML mappings for `StableFunction` and `IndexPairHash`; integration is with the reader/writer and lazy production consumption. Risks/study notes: parsing trusts serialized byte sizes and offsets with little explicit bounds checking, and the “skip names” path depends entirely on the recorded `NamesByteSize` being correct.
