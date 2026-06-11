# Research: sources/llvm-project/llvm/include/llvm/SandboxIR/Value.h

Source group: `group-006230-19dfafd197bb`
Grouped report: `Docs/researches/groups/group-006230-19dfafd197bb_research.md`

## `sources/llvm-project/llvm/include/llvm/SandboxIR/Value.h`
Purpose: root SandboxIR value abstraction, wrapping LLVM values and providing use/user traversal, type lookup, and replacement.

Important symbols/configuration: `ClassID` is generated from `.def` files; `Value` stores `SubclassID`, debug `UID`, raw `llvm::Value *Val`, and `Context &Ctx`. It provides `uses()`, `users()`, `getNumUses`, `getType`, `replaceUsesWithIf`, `replaceAllUsesWith`, and debug dumping helpers. `OpaqueValue` is the fallback wrapper for `MetadataAsValue` or `InlineAsm`.

Dependencies: depends on LLVM `Metadata`, `Value`, SandboxIR `Use`, `Type`, many friend classes, and `.def` registries.

Integration role: foundational wrapper that all SandboxIR IR objects inherit from. It is also the central place where LLVM values are mapped back into SandboxIR iteration and replacement APIs.

Risks: the file is deeply friend-heavy, which simplifies wrapper implementation but increases coupling. Comments note some SandboxIR instructions may represent multiple LLVM instructions, with `Val` pointing at the bottom-most one, so any code that assumes 1:1 mapping is wrong. Lifetime and consistency rely on `Context`.

Study notes: understand `Value` before anything else; most higher layers are additive. The user-iteration path is `Value -> UserUseIterator -> Use -> User`.
