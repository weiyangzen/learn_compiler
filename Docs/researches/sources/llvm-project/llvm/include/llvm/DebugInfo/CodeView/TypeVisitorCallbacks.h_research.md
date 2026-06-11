# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/CodeView/TypeVisitorCallbacks.h

Source group: `group-006184-4a90721d1215`
Grouped report: `Docs/researches/groups/group-006184-4a90721d1215_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/CodeView/TypeVisitorCallbacks.h`
Purpose: defines the base callback interface for type and field-list member visitation. Important symbols are no-op defaults for `visitUnknownType`, the two `visitTypeBegin` overloads, `visitTypeEnd`, member begin/end/unknown callbacks, and generated virtuals for every known type/member record from `CodeViewTypes.def`; dependencies are `TypeRecord.h` and `Error`. Integration role is the root abstraction for dumpers, mappers, serializers, and pipelines; risk is similar to symbol visitors: implementations need to tolerate sequential versus random-access visitation entry points.
