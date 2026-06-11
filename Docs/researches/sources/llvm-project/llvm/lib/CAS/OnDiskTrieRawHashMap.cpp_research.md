# Research: sources/llvm-project/llvm/lib/CAS/OnDiskTrieRawHashMap.cpp

Source group: `group-006268-2def6c5f0b20`
Grouped report: `Docs/researches/groups/group-006268-2def6c5f0b20_research.md`

## `sources/llvm-project/llvm/lib/CAS/OnDiskTrieRawHashMap.cpp`
Implements the on-disk CAS trie-backed raw hash map behind `OnDiskTrieRawHashMap`, with three core internals: `SubtrieSlotValue` encodes empty/data/subtrie slots via signed offsets, `SubtrieHandle` manages atomic subtrie nodes in a `MappedFileRegionArena`, and `TrieRawHashMapHandle` manages table header/root/record layout inside `DatabaseFile`. Integration is with LLVM CAS persistence, logging, and multithreaded validation/printing; the main algorithms are lock-free-ish `find`, lazy `insertLazy`, subtrie `sink` on collisions, and `TrieVisitor`-based validation. Risks/study notes: there is a visible bug in `SubtrieSlotValue::getSubtrieOffset(FileOffset)` returning `getDataOffset`, `TrieRawHashMapHandle::create` dereferences `*NumRootBits` before checking presence, `getOrCreateRoot` leaks a raced root by TODO, and visitor comments explicitly note cycle/corruption cases are not fully defended.
