# Research: sources/llvm-project/llvm/lib/ProfileData/ItaniumManglingCanonicalizer.cpp

Source group: `group-006376-db7345d10460`
Grouped report: `Docs/researches/groups/group-006376-db7345d10460_research.md`

## `sources/llvm-project/llvm/lib/ProfileData/ItaniumManglingCanonicalizer.cpp`
- Purpose: canonicalizes Itanium-demangler AST fragments so equivalent manglings can share stable keys and user-specified equivalences can be recorded safely.
- Important symbols/configuration: `FoldingSetNodeIDBuilder`, `profileCtor`/`profileNode`, `FoldingNodeAllocator` for AST interning, `CanonicalizerAllocator` for tracked-node/remapping policy, `addEquivalence`, and `canonicalize`/`lookup`.
- Dependencies/integration/risks/study notes: depends on `llvm::itanium_demangle` node/parser types and `FoldingSet`; risks are explicit non-support for `ForwardTemplateReference`, strict rejection on trailing junk, and remap safety that relies on “most recently created” and tracked-use heuristics; study `addEquivalence` first, then `parseMaybeMangledName`.
