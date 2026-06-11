# Research: sources/llvm-project/llvm/include/llvm/IR/GlobalObject.h

Source group: `group-006201-4a97a4694ce2`
Grouped report: `Docs/researches/groups/group-006201-4a97a4694ce2_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/GlobalObject.h`
Purpose: common base for independent global definitions with storage/code identity, specifically functions, global variables, and ifuncs.

Important symbols/configuration: extends `GlobalValue` with alignment encoding, section/comdat handling, metadata attachment indexing, and vcall visibility metadata. Important APIs include `getAlign`/`setAlignment`, `hasSection`/`getSection`/`setSection`/`setSectionPrefix`, `getComdat`/`setComdat`, metadata accessors/copying, `addTypeMetadata`, `setVCallVisibilityMetadata`, `getVCallVisibility`, and `canIncreaseAlignment()`.

Dependencies/integration: central to object-file-facing IR properties: sections, comdats, metadata, alignment, and devirtualization metadata. It relies on `Value` metadata infrastructure and `Comdat`.

Risks: alignment and other subclass data are bit-packed into limited storage. Section presence is tracked indirectly through subclass bits and context-managed storage, so direct assumptions about empty strings vs unset state are unsafe. Metadata copy helpers can adjust offsets, which is easy to misuse if the consumer forgets object-layout context.

Study notes: this class is the point where pure IR symbols pick up object-file concerns. Its metadata APIs are broader than instruction metadata because globals also carry type metadata and vcall visibility used by LTO/devirtualization.
