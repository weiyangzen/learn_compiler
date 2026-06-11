# Research: sources/llvm-project/clang/include/clang/AST/VTableBuilder.h

Source group: `group-004776-e6b49aed1020`
Grouped report: `Docs/researches/groups/group-004776-e6b49aed1020_research.md`

## `sources/llvm-project/clang/include/clang/AST/VTableBuilder.h`
Purpose: declares the full vtable layout model and ABI-specific vtable computation contexts for Itanium and Microsoft ABIs.

Important symbols/configuration:
- `VTableComponent` is the core tagged payload for vtable entries: vcall/vbase offsets, offset-to-top, RTTI, function pointers, destructor pointers, and unused function pointers.
- `VTableLayout` stores grouped vtable components, thunk records, and address-point maps.
- `VTableContextBase` owns thunk computation and declares `computeVTableRelatedInformation`.
- `ItaniumVTableContext` provides layout lookup, construction-vtable creation, method slot lookup, virtual-base offset lookup, and original-method tracking.
- `MicrosoftVTableContext` tracks `VFPtr` locations, `VFTable` layouts, vbtable indices, and method locations in Microsoft ABI form.
- `VPtrInfo`, `VirtualBaseInfo`, and `MethodVFTableLocation` model intermediate ABI facts.

Dependencies/integration:
- Depends on inheritance/layout headers, `GlobalDecl`, `Thunk.h`, `ABI.h`, and LLVM dense/small containers.
- Central integration point between semantic C++ class hierarchy analysis and backend-facing codegen for vtables/vbtables/thunks.

Risks:
- `VTableComponent` bit-packs offsets/pointers into a 64-bit payload and assumes 8-byte pointer alignment plus bounded offset size.
- ABI-specific behavior is split across two large context classes; subtle divergence is expected and easy to break.
- Many query methods force lazy computation, so cache invalidation and canonical-decl assumptions matter.

Study notes:
- Start with `VTableComponent`/`VTableLayout`, then read `ItaniumVTableContext` and `MicrosoftVTableContext` as separate policy engines.
- `GlobalDecl` handling for destructors is especially important for correct slot/thunk interpretation.
