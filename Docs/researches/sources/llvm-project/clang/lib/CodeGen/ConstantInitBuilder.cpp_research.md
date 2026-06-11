# Research: sources/llvm-project/clang/lib/CodeGen/ConstantInitBuilder.cpp

Source group: `group-004890-2e51079731e8`
Grouped report: `Docs/researches/groups/group-004890-2e51079731e8_research.md`

## `sources/llvm-project/clang/lib/CodeGen/ConstantInitBuilder.cpp`
- Purpose: out-of-line implementation for building LLVM constant initializers for globals, especially ABI-generated globals that may need deferred/self-referential assembly.
- Important symbols:
  - `ConstantInitFuture` is a movable handle over either a finished `llvm::Constant` or a live `ConstantInitBuilderBase`; `getType`, `abandon`, and `installInGlobal` are the key lifecycle operations.
  - `ConstantInitBuilderBase::{createGlobal,setGlobalInitializer,resolveSelfReferences,abandon}` manage final `llvm::GlobalVariable` creation plus cleanup of temporary self-reference placeholders.
  - `ConstantAggregateBuilderBase` handles aggregate layout concerns: `getRelativeOffset*`, `getAddrOf*Position`, `getGEPIndicesTo`, `addPlaceholderWithSize`, `getOffsetFromGlobalTo`, `finishArray`, `finishStruct`, `addSignedPointer`.
- Dependencies/configuration:
  - Heavy dependence on `CodeGenModule` for `Module`, `DataLayout`, integer types, pointer-auth helpers, and size constants.
  - Uses LLVM `ConstantExpr` GEP/ptrtoint/sub/trunc building; all offsets are computed as constant IR, not runtime code.
  - Pointer authentication is gated by `PointerAuthSchema` and `CGM.shouldSignPointer`.
- Integration role:
  - Bridges Clang ABI codegen with concrete LLVM global initializers, including relative pointers and self-references that cannot be emitted in one shot.
  - The dummy-global/self-reference mechanism lets aggregate builders describe “address of this field within this global” before the final global exists.
- Risks:
  - Many operations assume strict builder state (`Buffer.size()==1`, no placeholders during offset computation, `!Frozen`); misuse trips assertions.
  - `abandon(0)` replaces unresolved self-references with poison, so incomplete builder teardown can intentionally leave invalid IR rather than silently producing wrong references.
  - Relative offsets truncate to caller-supplied `offsetType`; narrowing is explicit and can lose information if the consumer picks too-small a type.
- Study notes:
  - Track `Buffer`, `Begin`, `CachedOffset*`, and `SelfReferences` together; those are the core state variables.
  - The self-reference flow is: create dummy `GlobalVariable` -> record GEP indices -> on finalization replace all uses with `gep @real_global, indices`.
