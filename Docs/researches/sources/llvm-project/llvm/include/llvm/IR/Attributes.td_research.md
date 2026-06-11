# Research: sources/llvm-project/llvm/include/llvm/IR/Attributes.td

Source group: `group-006197-d14106ea24d3`
Grouped report: `Docs/researches/groups/group-006197-d14106ea24d3_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/Attributes.td`
- Purpose: TableGen source of truth for LLVM attribute definitions, placement properties, intersection rules, and selected inline/merge compatibility rules.
- Important symbols/configuration: property classes (`FnAttr`, `ParamAttr`, `RetAttr`, `IntersectPreserve`, `IntersectAnd`, `IntersectMin`, `IntersectCustom`), base classes (`Attr`, `EnumAttr`, `IntAttr`, `TypeAttr`, `StrBoolAttr`, `ComplexStrAttr`, `ConstantRangeAttr`, `ConstantRangeListAttr`), then concrete attribute defs such as `Alignment`, `AllocKind`, `NoAlias`, `Memory`, `Range`, `UWTable`, etc. The file also encodes `CompatRule` and `MergeRule` records.
- Dependencies: consumed by TableGen to generate `Attributes.inc` and likely related compatibility/merge code.
- Integration role: declarative schema behind `Attribute::AttrKind` and many attribute semantics. Placement (`FnAttr`/`ParamAttr`/`RetAttr`) and intersection properties drive API/runtime behavior in `Attributes.h` and implementations.
- Risks: schema mistakes propagate into generated enums and compatibility rules; comments note intentionally conservative omission of some droppable attrs from intersection handling; attribute compatibility for inlining/outlining is partly declarative and partly delegated to named helper functions.
- Study notes: this file is the semantic catalog, not just an enum list. The `CompatRule`/`MergeRule` records are particularly important for understanding why inlining/merging preserves or rejects specific attribute combinations.
