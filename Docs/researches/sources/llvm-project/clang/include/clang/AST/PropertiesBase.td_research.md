# Research: sources/llvm-project/clang/include/clang/AST/PropertiesBase.td

Source group: `group-004773-942805d85e8c`
Grouped report: `Docs/researches/groups/group-004773-942805d85e8c_research.md`

## `sources/llvm-project/clang/include/clang/AST/PropertiesBase.td`
TableGen schema for AST property serialization/deserialization metadata. It defines reusable type descriptors (`PropertyType`, `EnumPropertyType`, `RefPropertyType`, `Array`, `Optional`, etc.), property declarations, creators, helpers, and discriminated-kind machinery (`PropertyTypeKind` / `PropertyTypeCase`). Most of the file specializes that DSL for `APValue`, `DeclarationName`, `TemplateName`, and `TemplateArgument`, including reconstruction code snippets and conditional fields. Risks are explicitly noted: property ordering matters for `Conditional`, optional packing conventions vary by type, and generated readers/writers must preserve ABI/serialization expectations exactly.
