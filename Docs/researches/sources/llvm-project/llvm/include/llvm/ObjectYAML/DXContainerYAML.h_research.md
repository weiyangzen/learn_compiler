# Research: sources/llvm-project/llvm/include/llvm/ObjectYAML/DXContainerYAML.h

Source group: `group-006225-a593dc9a1d0b`
Grouped report: `Docs/researches/groups/group-006225-a593dc9a1d0b_research.md`

## `sources/llvm-project/llvm/include/llvm/ObjectYAML/DXContainerYAML.h`
- Purpose: YAML schema for DirectX DXContainer files, including DXIL program parts, root signatures, PSV metadata, signatures, debug names, compiler version, and container header metadata.
- Important symbols: `DXContainerYAML::Object`, `FileHeader`, `Part`, `DXILProgram`, `ShaderFeatureFlags`, `ShaderHash`, root-signature family (`RootSignatureYamlDesc`, `RootParameterYamlDesc`, `DescriptorRangeYaml`, `StaticSamplerYamlDesc`), `PSVInfo`, `Signature`, and `fromDXContainer`.
- Dependencies/integration: depends on DXContainer binary structs, `Object/DXContainer.h`, DXIL/DXBC enums, YAML traits, and several context-sensitive mapping traits; supports obj2yaml/yaml2obj flows for HLSL-related binaries.
- Risks/study notes: this schema is highly computed: many binary-required offsets/sizes are optional in YAML and expected to be synthesized. Root-signature encoding flags and PSV version-sensitive layouts are the main ABI-sensitive areas.
