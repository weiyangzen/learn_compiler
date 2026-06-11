# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeTypeEnum.h

Source group: `group-006188-f96ba95e0760`
Grouped report: `Docs/researches/groups/group-006188-f96ba95e0760_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeTypeEnum.h`
Native raw symbol for enum types, including both full enum records and modified/unqualified wrappers. Key state is `Index`, optional `Record`, optional `Modifiers`, and optional backpointer `UnmodifiedType`; it also exposes child enumeration and underlying builtin-type access via `getUnderlyingBuiltinType()`. Dependencies include CodeView enum/modifier records and `NativeTypeBuiltin`; integration-wise it bridges CV enum storage to PDB enum symbol semantics. Risk/study note: the dual-constructor design means many accessors must branch on whether this object is a true enum record or a modifier view.
