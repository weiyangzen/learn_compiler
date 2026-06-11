# Research: sources/llvm-project/clang/lib/CodeGen/CGPointerAuthInfo.h

Source group: `group-004885-e7a8fc7aea15`
Grouped report: `Docs/researches/groups/group-004885-e7a8fc7aea15_research.md`

## `sources/llvm-project/clang/lib/CodeGen/CGPointerAuthInfo.h`
- Purpose: tiny value object for carrying pointer-authentication metadata through Clang CodeGen. It models whether a pointer is unsigned/signed/authenticated/stripped, which key is used, whether the pointer is an Objective-C ISA pointer, whether null pointers participate, and an optional LLVM discriminator value.
- Important symbols:
  - `CGPointerAuthInfo`: stores `PointerAuthenticationMode`, `IsIsaPointer`, `AuthenticatesNullValues`, `Key`, `llvm::Value *Discriminator`.
  - `isSigned()`, `shouldStrip()`, `shouldSign()`, `shouldAuth()`: encode the operational meaning of `PointerAuthenticationMode`.
  - `operator bool()`: treats “has auth info” as “is signed”.
  - `getKey()` / `getDiscriminator()`: guarded by `assert(isSigned())`.
- Dependencies/configuration:
  - Depends on `clang/Basic/LangOptions.h` for `PointerAuthenticationMode`.
  - Depends on LLVM IR types/values because discriminators are carried as `llvm::Value *`.
  - Constructor asserts discriminator type is integer or pointer, so callers must normalize IR operands before construction.
- Integration role: this is a lightweight contract object likely passed between higher-level CodeGen routines that decide when to sign, strip, or authenticate pointers before emitting LLVM IR.
- Risks:
  - `operator==` / `!=` compare only `Key`, `Discriminator`, and `AuthenticationMode`; they ignore `IsIsaPointer` and `AuthenticatesNullValues`. If equality is used for caching or deduplication, semantically different auth policies may compare equal.
  - Bitfield widths are tight (`AuthenticationMode : 2`, `Key : 2`), so enum/range expansion elsewhere would require this class to be updated.
  - `Discriminator` is a raw pointer with no ownership or lifetime guarantees.
- Study notes:
  - Track where `PointerAuthenticationMode` values are created to see how `Strip`, `SignAndStrip`, and `SignAndAuth` map to emitted intrinsics.
  - Audit every equality use site because of the omitted flags.
