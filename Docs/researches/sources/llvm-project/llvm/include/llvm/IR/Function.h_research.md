# Research: sources/llvm-project/llvm/include/llvm/IR/Function.h

Source group: `group-006201-4a97a4694ce2`
Grouped report: `Docs/researches/groups/group-006201-4a97a4694ce2_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/Function.h`
Purpose: declares the core `Function` IR object, representing a global function definition/declaration, its blocks, arguments, attributes, metadata, profile data, and various IR/codegen-facing properties.

Important symbols/configuration: `Function` derives from `GlobalObject` and `ilist_node<Function>`. Internals include lazily materialized `Argument` storage, `BasicBlock` list, block numbering/epoch state, `AttributeList`, preferred alignment, symbol table, and subclass bits for lazy arguments/prefix/prologue/personality/calling convention/GC. The API surface is large: creation helpers, intrinsic/libfunc caches, calling convention, entry counts/import GUIDs, GC name, exhaustive attribute add/remove/query methods, memory effect helpers, unwind/personality/prefix/prologue data, CFG viewing, block splicing/erasure, debug subprogram attachment, address-taken/deadness checks, and alignment/vscale queries.

Dependencies/integration: this is one of the central IR nodes and depends on almost every IR subsystem: blocks, arguments, attributes, calling conventions, debug info, metadata, profile annotations, DataLayout, CFG viewers, intrinsics, library info, and pass analyses.

Risks: many state bits and lazy behaviors exist behind innocuous accessors. Block numbering has an explicit epoch because analyses can silently become stale after renumbering. Attribute APIs are numerous and index-sensitive; mixing function/return/parameter index spaces is easy to get wrong. Body deletion and splicing mutate ownership deeply and can invalidate analyses.

Study notes: read this as three layers: global symbol semantics (`GlobalObject`), CFG/body ownership (`BasicBlocks`, arguments), and optimization/codegen contracts (attributes, profile data, personality, memory effects). The inline comments on subclass-data bit layout are especially useful for understanding serialized state density.
