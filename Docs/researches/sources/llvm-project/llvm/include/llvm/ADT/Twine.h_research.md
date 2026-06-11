# Research: sources/llvm-project/llvm/include/llvm/ADT/Twine.h

Source group: `group-006155-134b27f98158`
Grouped report: `Docs/researches/groups/group-006155-134b27f98158_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/Twine.h`
- Purpose: lightweight temporary string-concatenation rope for avoiding intermediate allocations in APIs that only need a string view at the call site.
- Important symbols: `Twine` stores up to two children (`LHS`/`RHS`) tagged by `NodeKind`; leaf kinds include C strings, `std::string`, `StringRef`, string literals, format objects, chars, decimal integers, and hex integers. Core operations are `concat`, `str`, `toVector`, `toStringRef`, `toNullTerminatedStringRef`, and `print`.
- Dependencies/integration: built on `SmallVector`, `StringRef`, `raw_ostream`, and `formatv_object_base`; many rendering functions are `LLVM_ABI` and out-of-line.
- Risks: not safe to store because it may reference temporaries/stack objects; invariants around nullary/unary/binary forms are subtle and enforced with asserts; null-twine semantics are special and propagate through concatenation.
- Study notes: the mental model is a tiny rope optimized for expression-temporary lifetimes. The inline `concat` aggressively folds unary children so common `a + b` cases stay cheap.
