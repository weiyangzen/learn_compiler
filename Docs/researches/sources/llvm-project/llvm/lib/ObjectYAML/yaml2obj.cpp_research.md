# Research: sources/llvm-project/llvm/lib/ObjectYAML/yaml2obj.cpp

Source group: `group-006373-f4d78ad2b294`
Grouped report: `Docs/researches/groups/group-006373-f4d78ad2b294_research.md`

## `sources/llvm-project/llvm/lib/ObjectYAML/yaml2obj.cpp`
- Purpose: dispatches parsed YAML documents to the correct object/archive emitter and offers a helper that returns an `ObjectFile`.
- Important symbols: `convertYAML` iterates YAML documents, selects `DocNum`, parses into `yaml::YamlObjectFile`, then dispatches to `yaml2archive`, `yaml2elf`, `yaml2coff`, `yaml2goff`, `yaml2macho`, `yaml2minidump`, `yaml2offload`, `yaml2wasm`, `yaml2xcoff`, or `yaml2dxcontainer`; `yaml2ObjectFile` materializes the output into a `MemoryBufferRef` and reparses it through `object::ObjectFile::createObjectFile`.
- Dependencies: `llvm/ObjectYAML/ObjectYAML.h`, `llvm/Object/ObjectFile.h`, YAML input support, error callback plumbing.
- Integration role: front door from YAML text into in-memory object bytes, shared by tools/tests that need generic format dispatch.
- Risks: only one requested document is converted; unknown top-level document kinds fail late with `"unknown document type"`; `yaml2ObjectFile` double-validates by reparsing emitted bytes, so backend writer bugs surface here.
- Study notes: this file is pure orchestration; per-format semantics live in the format-specific `yaml2*` implementations.
