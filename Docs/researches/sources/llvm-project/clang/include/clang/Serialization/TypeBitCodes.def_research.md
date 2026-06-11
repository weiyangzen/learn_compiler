# Research: sources/llvm-project/clang/include/clang/Serialization/TypeBitCodes.def

Source group: `group-004813-bbe879d209fe`
Grouped report: `Docs/researches/groups/group-004813-bbe879d209fe_research.md`

## `sources/llvm-project/clang/include/clang/Serialization/TypeBitCodes.def`
- Purpose: x-macro table mapping AST type classes to stable serialized bitcode record IDs.
- Important symbols: each `TYPE_BIT_CODE(TypeClass, ENUM_NAME, NumericCode)` entry defines the wire-format code for a type node; examples include `Pointer`, `FunctionProto`, `TemplateSpecialization`, `Auto`, `Atomic`, `BitInt`, HLSL-specific types, and newer sugar/attribute forms.
- Dependencies: meant to be included by code that defines `TYPE_BIT_CODE`.
- Integration role: this file is part of the serialization schema. Stable numeric assignments are important for reader/writer compatibility across implementations that consume these definitions.
- Risks: renumbering or reusing codes would break AST bitstream compatibility. The presence of many language-extension-specific entries shows format growth pressure.
- Study notes: treat this as an ABI manifest, not ordinary source logic.
