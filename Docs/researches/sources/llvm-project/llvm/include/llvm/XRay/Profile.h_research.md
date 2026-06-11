# Research: sources/llvm-project/llvm/include/llvm/XRay/Profile.h

Source group: `group-006249-48c7769b0371`
Grouped report: `Docs/researches/groups/group-006249-48c7769b0371_research.md`

## `sources/llvm-project/llvm/include/llvm/XRay/Profile.h`
`llvm::xray::Profile` models profiling-mode output as blocks of per-thread aggregated path data, with helpers to load profiles, merge by thread/stack, and derive profiles from traces. The important internals are `Block`, `Data`, and the trie-based path interning scheme (`TrieNode`, `Roots`, `PathIDMap`, `NextID`) that maps stack paths to stable `PathID`s. Dependencies include LLVM containers (`DenseMap`, `SmallVector`), `Expected`/`Error`, and a forward-declared `Trace`; integration-wise this is the higher-level aggregation layer above raw trace events. Risks/study notes: the path trie is stateful and copyable, so copy ctor/assignment correctness matters; `addBlock` explicitly rejects empty `PathData`, and `expandPath`/`internPath` are key places to inspect for path ordering and dedup semantics.
