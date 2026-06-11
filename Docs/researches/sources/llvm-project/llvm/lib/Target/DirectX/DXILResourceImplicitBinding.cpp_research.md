# Research: sources/llvm-project/llvm/lib/Target/DirectX/DXILResourceImplicitBinding.cpp

Source group: `group-006499-a092816906e2`
Grouped report: `Docs/researches/groups/group-006499-a092816906e2_research.md`

## `sources/llvm-project/llvm/lib/Target/DirectX/DXILResourceImplicitBinding.cpp`
- Purpose: assigns register slots to resources created with `dx_resource_handlefromimplicitbinding`, replacing them with explicit `handlefrombinding` intrinsics.
- Important symbols: `diagnoseImplicitBindingNotFound`, `assignBindings`, `ImplicitBindingCall`, and the pass `DXILResourceImplicitBinding`.
- Dependencies: consumes `DXILResourceBindingAnalysis` and `DXILResourceTypeAnalysis`; uses `findAvailableBinding` from binding analysis and DirectX resource intrinsics.
- Integration role: resolves frontend-generated implicit bindings into explicit register slots before validation and final metadata emission.
- Risks: binding reuse is keyed by `OrderID`, so all calls sharing an order reuse one allocated slot; failures leave `hasImplicitBinding` set and emit diagnostics, which downstream validation expects to catch/assert against.
- Study notes: the pass sorts all implicit-binding calls by order, allocates once per new order, then rewrites calls in place and deletes dead intrinsic declarations.
