# Research: sources/llvm-project/llvm/lib/ObjectYAML/DXContainerYAML.cpp

Source group: `group-006371-969282a86b5e`
Grouped report: `Docs/researches/groups/group-006371-969282a86b5e_research.md`

## `sources/llvm-project/llvm/lib/ObjectYAML/DXContainerYAML.cpp`
- **Purpose:** Implements YAML mapping plus binary-to-YAML extraction helpers for DXContainer structures.
- **Important symbols/configuration:** Flag encoders/decoders (`ShaderFeatureFlags`, `getEncodedFlags()` methods), `RootSignatureYamlDesc::create`, `PSVInfo` constructors and `mapInfoForVersion`, numerous `yaml::MappingTraits<>`, enum traits for DXBC/DXIL enums, and top-level reverse conversion `DXContainerYAML::fromDXContainer`.
- **Dependencies:** Bridges object-reader APIs (`object::DXContainer`, `object::DirectX::*`) with YAML-facing structs in `DXContainerYAML.h`; also uses `DXContainerConstants.def` macros to keep flag mappings aligned with binary definitions.
- **Integration role:** This file is both the schema definition for YAML input and the “obj2yaml” side for DXContainer dumping. The emitter consumes the structures populated here; `fromDXContainer` builds them from parsed binaries.
- **Risks:** Many mappings are version- and stage-dependent, especially for PSV and root signatures; incorrect context/version leads to wrong required fields. Flag macro expansion keeps code compact but spreads behavior across `.def` files not visible here. Some conversions preserve raw offsets/counts, so malformed binaries can round-trip into similarly malformed YAML.
- **Study notes:** Read in two passes: first the YAML `MappingTraits<>`, then `fromDXContainer()` for the reverse path. `PSVInfo::mapInfoForVersion()` is the key place where shader stage changes the schema.
