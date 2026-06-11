# Research: sources/llvm-project/llvm/include/llvm/Frontend/Offloading/PropertySet.h

Source group: `group-006194-7cf431fff6dc`
Grouped report: `Docs/researches/groups/group-006194-7cf431fff6dc_research.md`

## `sources/llvm-project/llvm/include/llvm/Frontend/Offloading/PropertySet.h`
- Purpose: common typed representation for offloading property registries plus JSON import/export helpers.
- Data model: `PropertyValue = variant<uint32_t, ByteArray>`, `PropertySet = map<string, PropertyValue>`, `PropertySetRegistry = map<string, PropertySet>`.
- Main APIs: `writePropertiesToJSON` and `readPropertiesFromJSON`.
- Dependencies: `SmallVector`, `Error`, `MemoryBufferRef`, STL `map`/`variant`.
- Integration role: standardized metadata interchange for offloading tools/components that need structured per-image or per-feature property payloads.
- Risks/study notes: the file snippet has no include guard, so consumers rely on surrounding build context or this being the complete upstream header; JSON schema details are not visible here.
