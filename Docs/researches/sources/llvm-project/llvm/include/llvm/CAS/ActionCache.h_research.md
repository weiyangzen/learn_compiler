# Research: sources/llvm-project/llvm/include/llvm/CAS/ActionCache.h

Source group: `group-006167-d295c5456bf4`
Grouped report: `Docs/researches/groups/group-006167-d295c5456bf4_research.md`

## `sources/llvm-project/llvm/include/llvm/CAS/ActionCache.h`
- Purpose: abstract cache from a pure “action key” to a CAS object result, with support for local or distributed backends.
- Key symbols: `CacheKey` byte-bag wrapper constructible from CAS entities, `ActionCache` interface with `get`, `put`, `validate`, and factory helpers for in-memory/on-disk caches.
- Integration/risk/study: `put` asserts matching hash schema between cache and result CAS context; cache poisoning is explicitly called out if the same action maps to multiple results.
