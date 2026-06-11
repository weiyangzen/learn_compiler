# Research: sources/llvm-project/llvm/lib/Support/TrieRawHashMap.cpp

Source group: `group-006390-b11e4a9d7acc`
Grouped report: `Docs/researches/groups/group-006390-b11e4a9d7acc_research.md`

## `sources/llvm-project/llvm/lib/Support/TrieRawHashMap.cpp`
- Purpose: provides the implementation for a lock-free-ish/thread-safe trie-backed raw hash map used by `ThreadSafeTrieRawHashMapBase`, storing values behind hash-indexed subtries.
- Important symbols: `TrieNode` base tags nodes as content vs subtrie; `TrieContent` stores offsets to the value payload and hash bytes inside one allocation; `TrieSubtrie` is a trailing-object array of `LazyAtomicPointer<TrieNode>` slots plus structural metadata (`StartBit`, `NumBits`, `Size`, `Next` ownership link); `ImplType` owns the root subtrie, content allocator, and linked list of allocated subtries.
- Insert/find behavior: `find()` walks hash-derived indices and either returns an exact match or a “hint” (`PointerBase(S, Index, StartBit)`) pointing to an empty/colliding slot. `insert()` uses `loadOrGenerate()` to construct content atomically, returns existing content on exact hash match, or repeatedly `sink()`s colliding content into deeper subtries until indices diverge.
- Dependencies: `TrieHashIndexGenerator` drives bit-sliced traversal, `LazyAtomicPointer` provides atomic slot ops and lazy generation, `ThreadSafeAllocator<BumpPtrAllocator>` backs value storage, LLVM RTTI helpers (`cast`, `dyn_cast`) distinguish node kinds.
- Integration role: subclasses supply object layout parameters (`ContentAllocSize`, `ContentAllocAlign`, `ContentOffset`) and a value destructor passed to `destroyImpl()`. The map is optimized for storing pre-hashed data with custom inline layouts.
- Risks: correctness depends on caller-provided constructor writing the hash to stable storage and returning the right pointer. `destroyImpl()` must be called by subclasses before base destruction or an assertion fires. Destruction scans every slot in every subtrie because occupancy bitsets are only a FIXME, so sparse large tries can make teardown expensive.
- Study notes: subtries are separately owned through a linked list headed from the root’s `Next`, not by recursive ownership from slots. `getTriePrefixAsString()` reconstructs a readable prefix from the first content found under a subtrie, mixing whole-byte hex with bracketed raw bits for partial-byte prefixes.
