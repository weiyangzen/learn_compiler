# Research: sources/llvm-project/clang/lib/CodeGen/Address.h

Source group: `group-004871-98a980fd7fe0`
Grouped report: `Docs/researches/groups/group-004871-98a980fd7fe0_research.md`

## `sources/llvm-project/clang/lib/CodeGen/Address.h`
Purpose: defines the core IRGen address abstractions that carry pointer, pointee IR type, alignment, non-null knowledge, and optionally pointer-authentication state.

Important symbols/configuration:
- `RawAddress` is the minimal unsigned-pointer form: pointer + element type + `CharUnits` alignment + known-nonnull bit.
- `Address` extends that with signed-pointer support via `CGPointerAuthInfo` and deferred `Offset`; `emitRawPointer` authenticates/applies offset lazily.
- `ConstantAddress` narrows `RawAddress` to constant LLVM pointers.
- Utility mutators such as `withElementType`, `withAlignment`, `withPointer`, `replaceBasePointer`, `setKnownNonNull` preserve invariants while changing one dimension.

Dependencies:
- `CGPointerAuthInfo`, `CharUnits`, LLVM `Value`, `PointerType`, `Constant`, `PointerIntPair`.
- `CodeGenFunction` is needed only when materializing signed pointers (`emitRawPointerSlow`, resigning).

Integration role:
- `Address` is a foundational CodeGen carrier used below `LValue`: loads/stores, GEPs, casts, atomics, temporaries, and pointer-auth flows all rely on it.

Risks:
- Invariants are strict: non-null pointer, non-null element type, non-zero alignment.
- `withElementType` and `setElementType` are semantically delicate for signed/offset addresses.
- Confusing base pointer vs authenticated raw pointer can produce wrong IR when pointer auth is enabled.

Study notes:
- Distinguish “base pointer” from “usable raw pointer”.
- Track where callers intentionally stay in `Address` form to delay auth and preserve alignment metadata.
