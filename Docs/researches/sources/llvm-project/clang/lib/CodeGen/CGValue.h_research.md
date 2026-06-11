# Research: sources/llvm-project/clang/lib/CodeGen/CGValue.h

Source group: `group-004886-47824fa7995a`
Grouped report: `Docs/researches/groups/group-004886-47824fa7995a_research.md`

## `sources/llvm-project/clang/lib/CodeGen/CGValue.h`
- Purpose: defines core CodeGen value wrappers that preserve C/C++ semantic categories over raw LLVM IR values: `RValue`, `LValue`, and `AggValueSlot`.
- Important symbols: `RValue` models scalar/complex/aggregate results; `LValue` models simple addresses, bitfields, vector/extvector/matrix elements, global registers, qualifiers, TBAA, ARC lifetime, pointer-auth, and alignment provenance; `AggValueSlot` tracks aggregate destination storage plus aliasing, overlap, zeroed-state, destructor ownership, GC barriers, and sanitizer status.
- Dependencies: depends on `Address`, `CGPointerAuthInfo`, `CodeGenTBAA`, `EHScopeStack`, `ASTContext`, `QualType`, and LLVM value/type classes. Several helpers expect a `CodeGenFunction` for raw/resigned pointer emission.
- Integration role: this is foundational plumbing used across the entire CodeGen library, including thunk code in `CGVTables.cpp` where `RValue`, `Address`, and aggregate return slots are manipulated explicitly.
- Risks: many invariants are enforced only with assertions, especially flavor/type access, nonzero alignment, and subtype-specific getters. Because unions back multiple representations, misuse can silently corrupt semantics in release builds. Pointer-auth and overlap/alias flags also affect correctness in ways that are easy to miss.
- Study notes: understand `Address` plus `Qualifiers` first, then how `LValue` refines addressable storage categories, then how `AggValueSlot` encodes construction/store constraints. This header explains much of CodeGen’s “value semantics beyond llvm::Value*”.
