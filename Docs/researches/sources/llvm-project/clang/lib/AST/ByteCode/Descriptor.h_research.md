# Research: sources/llvm-project/clang/lib/AST/ByteCode/Descriptor.h

Source group: `group-004822-4c83cde26bad`
Grouped report: `Docs/researches/groups/group-004822-4c83cde26bad_research.md`

## `sources/llvm-project/clang/lib/AST/ByteCode/Descriptor.h`
Purpose: Declares storage descriptors, inline metadata formats, and block ctor/dtor callback types.

Important symbols/configuration: `BlockCtorFn` and `BlockDtorFn` define allocation-time and destruction-time hooks; `GlobalInlineDescriptor` tracks global initializer status; `Lifetime` enumerates object lifetime state; `InlineDescriptor` is embedded before composite subobjects and carries flags like `IsConst`, `IsInitialized`, `IsBase`, `IsVirtualBase`, `IsActive`, `InUnion`, `IsFieldMutable`, `IsConstInMutable`, `IsArrayElement`, and `IsVolatile`. `Descriptor` itself stores source origin, sizing, primitive/record/array identity, mutability flags, and ctor/dtor hooks.

Dependencies: Depends on `InitMap`, `PrimType`, Clang AST `Decl`/`Expr`, and `Record`.

Integration role: This is the canonical ABI/layout description used by blocks, pointers, evaluators, dynamic allocation, dumping, and diagnostics.

Risks: The distinction between metadata size, storage size, element size, and allocation size is critical. Unknown-size arrays use sentinel `UnknownSizeMark`, so callers must not blindly call `getSize()`. Many invariants are asserted rather than encoded in types.

Study notes: Learn `Descriptor`’s category predicates (`isPrimitive`, `isPrimitiveArray`, `isCompositeArray`, `isRecord`, `isUnion`) first; most subsystem control flow branches on them.
