# Research: sources/llvm-project/clang/lib/AST/APValue.cpp

Source group: `group-004819-2173a2f8cfca`
Grouped report: `Docs/researches/groups/group-004819-2173a2f8cfca_research.md`

## `sources/llvm-project/clang/lib/AST/APValue.cpp`
- Purpose: the visible excerpt implements core `APValue` mechanics for constant-evaluation values: tagged-union storage, lvalue identity/path handling, copying/moving/destruction, profiling/hashing, pretty-printing, and linkage computation.
- Important symbols: `TypeInfoLValue`; `APValue::LValueBase`, `LValuePathEntry`, and helper storage structs `LV`, `MemberPointerData`, `Arr`, `StructData`, `UnionData`; lifecycle methods like copy/move ctor, assignment, `DestroyDataAndMakeUninit`, `needsCleanup`, `swap`; semantic utilities like `Profile`, `printPretty`, `toIntegralConstant`, `setLValue`, `MakeLValue`, and `LinkageComputer::getLVForValue`.
- Dependencies: broad AST surface area including `ASTContext`, declarations, expressions, types, `CharUnits`, plus LLVM hashing, folding sets, diagnostics, and streams.
- Integration role: `APValue` is a foundational AST/constexpr container. This code underpins constant evaluation results, structural hashing, diagnostics formatting, DenseMap/FoldingSet use, and linkage/visibility reasoning.
- Risks: this is manually managed tagged-union code with placement new, raw arrays, explicit destructors, and `memcpy`, so invariants are subtle and bug-prone; many correctness conditions are assert-only; pretty-printing behavior depends on having enough type/context information to interpret lvalue bases and paths.
- Study notes: identities are aggressively canonicalized (`getCanonicalDecl`, canonical types) for stable comparison; lvalue and member-pointer paths use inline storage before spilling to heap; array profiling intentionally normalizes trailing filler-equivalent elements to avoid representation-dependent hashes.
