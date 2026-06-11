# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/Utils/AMDGPUDelayedMCExpr.cpp

Source group: `group-006465-da5d1a993a45`
Grouped report: `Docs/researches/groups/group-006465-da5d1a993a45_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/Utils/AMDGPUDelayedMCExpr.cpp`
Purpose: implements deferred resolution of `MCExpr` values into MsgPack document nodes when values are not immediately absolute at metadata construction time.

- `getNode` is the conversion point from an evaluated `MCValue` into a concrete `msgpack::DocNode`, supporting only `Int`, `UInt`, and `Boolean`; unsupported types produce an empty node.
- `DelayedMCExprs::assignDocNode` opportunistically resolves an expression immediately if `evaluateAsRelocatable` returns an absolute value; otherwise it records `(DocNode ref, type, expr)` in `DelayedExprs`.
- `resolveDelayedExpressions` is an all-or-nothing drain loop: it processes the queue in order and stops with `false` on the first expression that is still non-absolute. Successfully resolved nodes are overwritten in place.
- `clear` and `empty` are simple queue lifecycle helpers.
- Integration role: this is a small but important support class for metadata emitters that need to build a structured MsgPack document before MC expressions are fully resolved, notably PAL metadata.
- Risks: only absolute expressions are supported. Any relocatable/non-constant expression left at emission time causes failure to resolve. Also, the queue stores references to `DocNode`s, so node lifetime and document stability must outlive the delayed resolution pass.
- Study notes: understand this together with its only visible consumer, `AMDGPUPALMetadata`, where deferred register counts and register values are attached to metadata fields before final blob/string emission.
