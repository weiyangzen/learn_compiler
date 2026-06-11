# Research: sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenCleanup.h

Source group: `group-004859-1d8baf40a45e`
Grouped report: `Docs/researches/groups/group-004859-1d8baf40a45e_research.md`

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenCleanup.h`
Purpose: declarations for cleanup/EH scope abstractions used by CIRGen.

- Important symbols: `CatchTypeInfo`, `EHScope`, `EHCleanupScope`, `EHScopeStack::iterator`, `EHPersonality`.
- `EHScope` models high-level protected scopes with kind tags (`Cleanup`, `Terminate`, `Filter`), enclosing EH linkage, and `scopeMayThrow`.
- `EHCleanupScope` extends that with normal/EH cleanup flags, activation state, optional `activeFlag`, enclosing normal cleanup link, cleanup payload size, and attached `cir::CleanupScopeOp`.
- Bitfields are compact and semantically important: `isNormalCleanup`, `isEHCleanup`, `isActive`, `testFlagInNormalCleanup`, `testFlagInEHCleanup`, `cleanupSize`.
- `EHScopeStack::iterator` walks a raw storage buffer; cleanup sizes are part of iterator correctness and ABI-like layout inside the scope stack.
- `EHPersonality` centralizes exception personality selection and identity checks (`usesFuncletPads`, `isMSVCPersonality`, `isWasmPersonality`).
- Integration role: this header is the contract between cleanup producers in CIRGenFunction and the storage/emission machinery implemented in `CIRGenCleanup.cpp` and exception handling in `CIRGenException.cpp`.
- Risks: `Filter` and `Terminate` iterator cases are currently `llvm_unreachable`; `EHCleanupScope::destroy`/`markEmitted` are placeholders; behavior depends on raw-buffer lifetime discipline rather than ordinary C++ destructors.
- Study notes: understand the active-flag fields before reading cleanup emission sites; they explain why some cleanups survive deactivation for early-exit paths.
