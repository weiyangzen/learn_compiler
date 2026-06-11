# Research: sources/llvm-project/llvm/include/llvm/Object/TapiUniversal.h

Source group: `group-006225-a593dc9a1d0b`
Grouped report: `Docs/researches/groups/group-006225-a593dc9a1d0b_research.md`

## `sources/llvm-project/llvm/include/llvm/Object/TapiUniversal.h`
- Purpose: models a multi-architecture TAPI file as a `Binary` exposing per-arch `TapiFile` views.
- Important symbols: `TapiUniversal`, nested `ObjectForArch`, `object_iterator`, `Library` descriptor, `getAsObjectFile`, `getInterfaceFile`, `getNumberOfObjects`.
- Dependencies/integration: depends on text API parsing plus Mach-O architecture mapping helpers; conceptually parallels `MachOUniversalBinary` but for stub libraries rather than fat binary payloads.
- Risks/study notes: architecture list comes from parsed interface metadata, not from embedded binary slices. The optional `DocumentIdx` suggests multi-document or inlined-library structure that consumers may need to preserve.
