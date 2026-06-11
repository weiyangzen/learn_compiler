# Research: sources/llvm-project/llvm/include/llvm/Support/KnownBits.h

Source group: `group-006235-11ef6d4f2a81`
Grouped report: `Docs/researches/groups/group-006235-11ef6d4f2a81_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/KnownBits.h`
Purpose: bit-level abstract domain for integer analysis, tracking which bits are definitely zero or one. Important symbols: `KnownBits { APInt Zero, One; }`, lattice combinators (`intersectWith`, `unionWith`), range queries (`getMinValue`, `getSignedMaxValue`), population/leading/trailing counts, and a large set of transfer functions for arithmetic, shifts, comparisons, saturating ops, etc. Dependencies: `APInt`, `Compiler.h`, `std::optional`; most heavy algorithms are only declared here and defined in a `.cpp`. Integration role: this is a core support abstraction for optimizer/value-tracking logic and target-independent reasoning about IR semantics. Risks/study notes: callers must preserve the invariant that `Zero` and `One` widths match and avoid conflict unless representing an impossible state; many APIs assume careful signedness interpretation; the large static API surface suggests this header is central but semantically subtle, especially around saturation, exact flags, and sign-bit reasoning.
