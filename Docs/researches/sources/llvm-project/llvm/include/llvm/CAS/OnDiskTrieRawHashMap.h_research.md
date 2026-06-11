# Research: sources/llvm-project/llvm/include/llvm/CAS/OnDiskTrieRawHashMap.h

Source group: `group-006168-ec7fd2703b6a`
Grouped report: `Docs/researches/groups/group-006168-ec7fd2703b6a_research.md`

## `sources/llvm-project/llvm/include/llvm/CAS/OnDiskTrieRawHashMap.h`
- Purpose: persistent, thread-safe, mostly lock-free trie-backed hash map for fixed-size binary hash keys.
- Important symbols: validation API, pointer wrappers `ConstOnDiskPtr`/`OnDiskPtr` over packed `FileOffset`, `find`, `recoverFromFileOffset`, `insertLazy`, `insert`, `size`, `capacity`, `create`.
- Dependencies/integration: foundational storage primitive for higher-level on-disk CAS DBs; uses atomics in shared mapped files plus sparse filesystem locking; supports logger injection.
- Risks/study notes: header explicitly says format is system-dependent and unsuitable for moving across systems; atomic mmap access is unsafe on network filesystems; `insertLazy` warns that construction callbacks can run even if final insertion loses a race, so callers must handle leaked tentative allocations.
