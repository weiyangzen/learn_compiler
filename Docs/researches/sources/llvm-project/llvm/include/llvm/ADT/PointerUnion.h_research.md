# Research: sources/llvm-project/llvm/include/llvm/ADT/PointerUnion.h

Source group: `group-006153-510c2219af0a`
Grouped report: `Docs/researches/groups/group-006153-510c2219af0a_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/PointerUnion.h`
- Purpose: discriminated union of distinct pointer types with the discriminator encoded into low bits, but with automatic tag assignment.
- Key pieces: supports both fixed-width tags (when all pointer types have enough low bits) and variable-width escape-coded tags (for heterogeneous alignments); constructors/assignments are generated through `PointerUnionMembers`; LLVM casting support is provided through `CastInfo`, and `PointerLikeTypeTraits` exposes remaining spare low bits.
- Dependencies / role / risks: depends on `PointerIntPair`, `Casting.h`, `STLExtras`, `DenseMapInfo`, and pointer-like traits; heavily used for compact AST/IR handles that can carry one of several pointer types. Risks: variable-width mode requires types ordered by non-decreasing `NumLowBitsAvailable`, `isNull()` logic differs across encoding modes, `getAddrOfPtr1()` only works for the first alternative with tag 0 and raw-preserving traits, and repeated alternative types are forbidden at compile time.
