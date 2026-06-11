# Research: sources/llvm-project/llvm/include/llvm/IR/Value.h

Source group: `group-006219-d7d5974b9d7c`
Grouped report: `Docs/researches/groups/group-006219-d7d5974b9d7c_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/Value.h`
- Purpose: declares `llvm::Value`, the base of LLVM IR values, including naming, use-list management, metadata attachment, pointer-stripping helpers, and RTTI support.
- Important symbols: compact bitfields for subclass id/state (`SubclassID`, `NumUserOperands`, `HasName`, `HasHungOffUses`, etc.); nested `use_iterator_impl` and `user_iterator_impl`; RAUW APIs (`replaceAllUsesWith`, `replaceNonMetadataUsesWith`, `replaceUsesWithIf`); use/user traversal; droppable-use helpers; metadata APIs; pointer and offset stripping helpers; `sortUseList` and `reverseUseList`; `ValueTy` enum populated from `Value.def`.
- Dependencies/integration: the `UseList` is the anchor used by `Use`/`User`; naming interacts with module symbol tables; metadata interacts with `MDNode`/`ValueAsMetadata`; C bindings via `DEFINE_ISA_CONVERSION_FUNCTIONS(Value, LLVMValueRef)`.
- Risks/study notes: many methods assert full module materialization before inspecting uses; `ConstantData` has no use-list; `mutateType` is explicitly dangerous; `sortUseList` rebuilds `Prev` pointers after mergesort and assumes list integrity; the hand-rolled `isa_impl` specializations depend on `Value.def` ordering.
