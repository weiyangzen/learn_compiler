# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/JITLink.h

Source group: `group-006190-9d537c023d3c`
Grouped report: `Docs/researches/groups/group-006190-9d537c023d3c_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/JITLink.h`
- Purpose: core JITLink object model and pass pipeline. Important symbols are `JITLinkError`, `Edge`, `Addressable`, `Block`, `Symbol`, `Section`, `LinkGraph`, `BlockAddressMap`, `SymbolAddressMap`, `PassConfiguration`, `JITLinkContext`, and top-level `createLinkGraphFromObject` / `link`.
- Dependencies / integration: this is the central ABI between object parsers, target fixup logic, passes, symbol resolution, and memory managers; it uses ORC address/symbol types, graph-owned allocation, and a staged pipeline from pre-prune through post-fixup. Risks and study notes: many invariants are enforced only by asserts, lifetime is graph-owned and pointer-heavy, `splitBlock` can invalidate incoming-edge assumptions, and mutability/final-address phases are explicit and easy to misuse.
