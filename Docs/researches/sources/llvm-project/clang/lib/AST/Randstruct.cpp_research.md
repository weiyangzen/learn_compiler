# Research: sources/llvm-project/clang/lib/AST/Randstruct.cpp

Source group: `group-004836-f3011c3e8c9a`
Grouped report: `Docs/researches/groups/group-004836-f3011c3e8c9a_research.md`

## `sources/llvm-project/clang/lib/AST/Randstruct.cpp`
- Purpose: implements Clang’s structure-field layout randomization pass for hardening.
- Important symbols: `randstruct::randomizeStructureLayout`, internal `Bucket` / `BitfieldRunBucket`, and `randomizeStructureLayoutImpl`.
- Algorithm: fields are grouped into best-effort cache-line-sized buckets (`CACHE_LINE = 64`), oversized fields get isolated, adjacent non-zero bitfields are preserved as unshuffled runs, then buckets are shuffled and non-bitfield contents inside each bucket are shuffled.
- Determinism/configuration: the RNG seed is derived from `LangOpts.RandstructSeed + RD->getNameAsString()`, so the result is stable for a given seed and record name.
- Integration role: operates on `RecordDecl` members, preserving non-field decls that must stay ordered (`StaticAssertDecl`, `IndirectFieldDecl`) and keeping flexible arrays or tiny terminal constant arrays at the end.
- Risks: the cache-line constant is hardcoded; packing uses `getTypeInfo(...).Width` and simple fit heuristics rather than ABI layout simulation; randomization is skipped for empty records and terminal flexible-array-like members.
- Study notes: the function rewrites declaration order, not final byte offsets directly; the surrounding layout pipeline must still honor ABI constraints after this reordered field list.
