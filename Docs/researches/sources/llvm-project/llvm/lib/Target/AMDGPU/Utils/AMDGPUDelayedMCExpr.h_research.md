# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/Utils/AMDGPUDelayedMCExpr.h

Source group: `group-006465-da5d1a993a45`
Grouped report: `Docs/researches/groups/group-006465-da5d1a993a45_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/Utils/AMDGPUDelayedMCExpr.h`
Purpose: declaration of the small deferred-MC-expression helper used to postpone MsgPack node assignment until `MCExpr`s become absolute.

- `DelayedMCExprs` owns a `std::deque<Expr>` where each `Expr` stores a `msgpack::DocNode&`, desired `msgpack::Type`, and `const MCExpr*`.
- Public API is intentionally tiny: `assignDocNode`, `resolveDelayedExpressions`, `clear`, and `empty`.
- The design choice to store `DocNode&` rather than copies means it mutates an already-built document in place during final resolution.
- Integration role: acts as the bridge between MC-layer symbolic expressions and the metadata document model, avoiding premature stringification or ad hoc side channels.
- Risks: reference members make object lifetime and copy/move behavior sensitive; correctness depends on referenced `DocNode`s remaining valid. There is also no partial-resolution/reporting API beyond the final boolean.
- Study notes: treat this as a stateful queue, not a general expression engine. It is specialized for metadata assembly pipelines.
