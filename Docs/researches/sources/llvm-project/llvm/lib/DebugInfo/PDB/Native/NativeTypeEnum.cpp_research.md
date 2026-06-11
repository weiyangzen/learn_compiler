# Research: sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/NativeTypeEnum.cpp

Source group: `group-006328-9762a491f803`
Grouped report: `Docs/researches/groups/group-006328-9762a491f803_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/NativeTypeEnum.cpp`
- Wraps CodeView `EnumRecord` or a modified enum (`ModifierRecord`) as a PDB enum type, with child enumeration implemented by the private `NativeEnumEnumEnumerators`.
- Important logic includes traversal of field lists and continuations, mapping underlying simple type to `PDB_BuiltinType`, propagating modifier flags, and exposing enum traits from `ClassOptions`.
- Integration spans `TpiStream`, `LazyRandomTypeCollection`, `SymbolCache`, and `NativeSymbolEnumerator`. Risk: many semantics assume the underlying type is a direct simple type; corrupt or unusual records degrade to `PDB_BuiltinType::None`/length 0.
