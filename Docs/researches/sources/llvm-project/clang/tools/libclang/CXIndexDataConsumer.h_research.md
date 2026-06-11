# Research: sources/llvm-project/clang/tools/libclang/CXIndexDataConsumer.h

Source group: `group-006102-cbdfef6f0c7f`
Grouped report: `Docs/researches/groups/group-006102-cbdfef6f0c7f_research.md`

## `sources/llvm-project/clang/tools/libclang/CXIndexDataConsumer.h`
- Purpose: declares libclang’s indexing bridge from Clang AST/index callbacks to stable C API structs (`CXIdx*`). `CXIndexDataConsumer` subclasses `index::IndexDataConsumer` and owns callback state, TU handle, scratch allocators, and client object maps.
- Important symbols/config: `ScratchAlloc` wraps `BumpPtrAllocator` lifetime via `StrAdapterCount`; `EntityInfo`, `ContainerInfo`, `DeclInfo` and specialized ObjC/C++ variants mirror libclang ABI payloads; `AttrListInfo` retains attribute arrays with manual intrusive refcounting; option gates include `CXIndexOpt_SuppressRedundantRefs`, `CXIndexOpt_IndexFunctionLocalSymbols`, and `CXIndexOpt_IndexImplicitTemplateInstantiations`.
- Dependencies/integration/risk: depends on Clang AST/Index internals, `CXCursor`, and `Index_Internal.h`; integrates directly with `Indexing.cpp` and client callbacks via `IndexerCallbacks`. Main risks are lifetime coupling to bump allocation, manual refcount correctness in `AttrListInfo`, and many declaration-specialized paths that must remain ABI-compatible with the public C structs.
