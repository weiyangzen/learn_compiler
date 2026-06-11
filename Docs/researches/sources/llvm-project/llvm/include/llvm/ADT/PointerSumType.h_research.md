# Research: sources/llvm-project/llvm/include/llvm/ADT/PointerSumType.h

Source group: `group-006153-510c2219af0a`
Grouped report: `Docs/researches/groups/group-006153-510c2219af0a_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/PointerSumType.h`
- Purpose: explicit tagged union over pointer-like types, where each member is declared as `PointerSumTypeMember<Tag, PointerT, TraitsT>`.
- Key pieces: low pointer bits store the discriminant; `PointerSumTypeHelper` resolves type-by-tag at compile time and computes `NumTagBits`, `PointerMask`, and `TagMask`; API centers on `set<N>`, `create<N>`, `getTag`, `is<N>`, `get<N>`, `cast<N>`, `clear`, and zero-tag address access.
- Dependencies / role / risks: depends on `PointerLikeTypeTraits`, `DenseMapInfo`, and `bit_cast`; it is the more configurable sibling of `PointerUnion`, useful when tags or traits must be chosen explicitly. Risks: only static tag-based access is supported, all members must fit within the minimum available low bits, and `getAddrOfZeroTagPointer()` only works for a zero-valued minimum tag whose traits leave the stored pointer unchanged.
