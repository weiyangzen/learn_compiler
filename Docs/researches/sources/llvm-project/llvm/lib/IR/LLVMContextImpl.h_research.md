# Research: sources/llvm-project/llvm/lib/IR/LLVMContextImpl.h

Source group: `group-006351-1889786be23d`
Grouped report: `Docs/researches/groups/group-006351-1889786be23d_research.md`

## `sources/llvm-project/llvm/lib/IR/LLVMContextImpl.h`
- Purpose: defines the full private data model for `LLVMContext`, including uniquing keys for types/metadata and the storage for virtually all context-owned IR state.
- Important symbols: `DenseMapInfo<APFloat>`, `AnonStructTypeKeyInfo`, `FunctionTypeKeyInfo`, and `TargetExtTypeKeyInfo` drive type uniquing; `MDNodeOpsKey`, `MDNodeKeyImpl<>`, `MDNodeSubsetEqualImpl<>`, and `MDNodeInfo<>` define metadata hashing/equality; `LLVMContextImpl` contains caches for constants, types, metadata attachments, bundle tags, sync scopes, debug ODR maps, pass-gate pointer, and trailing debug records.
- Dependencies/configuration: pulls in most IR core headers plus `ConstantsContext.h`; many metadata specializations intentionally hash only subsets of fields for performance, relying on full equality afterward.
- Integration role: this header is the internal schema for LLVM IR context state, and the metadata/type uniquing policy lives here, not in the public `LLVMContext` API.
- Risks: hash/equality subset rules are subtle and performance-sensitive; many tables store raw pointers with context-lifetime assumptions; comments document cases where intentionally weaker hashes trade correctness checks for speed.
- Study notes: focus first on `LLVMContextImpl` fields, then on the key structs for `FunctionType`, anonymous structs, target extension types, and debug metadata nodes.
