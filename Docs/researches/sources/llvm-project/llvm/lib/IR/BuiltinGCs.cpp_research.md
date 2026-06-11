# Research: sources/llvm-project/llvm/lib/IR/BuiltinGCs.cpp

Source group: `group-006345-5b3b0ebe0370`
Grouped report: `Docs/researches/groups/group-006345-5b3b0ebe0370_research.md`

## `sources/llvm-project/llvm/lib/IR/BuiltinGCs.cpp`
- Purpose: defines built-in `GCStrategy` subclasses and registers them in the runtime GC registry.
- Important symbols: `ErlangGC`, `OcamlGC`, `ShadowStackGC`, `StatepointGC`, `CoreCLRGC`, static `GCRegistry::Add<...>` registrations, and `linkAllBuiltinGCs()`.
- Dependencies: uses `GCStrategy`, `GCRegistry`, pointer/address-space inspection via `PointerType`, and RTTI helpers from `Casting.h`.
- Integration role: provides named collector strategies discoverable at runtime by frontends/passes. `StatepointGC` and `CoreCLRGC` explicitly enable `UseStatepoints`/`UseRS4GC` and disable old `gc.root` lowering knobs.
- Risks: `isGCManagedPointer()` hardcodes `addrspace(1)` for both statepoint examples; this is documented as example behavior, but consumers must not treat it as a universal policy. Registration depends on static initialization order within the linked library.
- Study notes: this file is intentionally thin; the interesting behavior is in downstream lowering/printer code named in comments and in generic `GCStrategy` consumers.
