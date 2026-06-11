# Research: sources/llvm-project/llvm/lib/Analysis/TypeBasedAliasAnalysis.cpp

Source group: `group-006261-92631fff874d`
Grouped report: `Docs/researches/groups/group-006261-92631fff874d_research.md`

## `sources/llvm-project/llvm/lib/Analysis/TypeBasedAliasAnalysis.cpp`
Purpose: Implements LLVM’s metadata-driven Type-Based Alias Analysis (TBAA), including legacy scalar TBAA and newer struct-path, size-aware TBAA, and exposes both new-pass-manager and legacy wrapper-pass entry points.

Important symbols/configuration:
- `EnableTBAA`: hidden `cl::opt<bool>` kill switch for the whole analysis.
- `isNewFormatTypeNode`, `isStructPathTBAA`: format detection helpers that decide how metadata operands are interpreted.
- `TBAANodeImpl`, `TBAAStructTagNodeImpl`, `TBAAStructTypeNode`: wrappers over `MDNode` layouts; they centralize parent traversal, immutability bits, field lookup, offsets, and new-format size handling.
- `TypeBasedAAResult::{alias, aliasErrno, getModRefInfoMask, getMemoryEffects, getModRefInfo, Aliases, shouldUseTBAA}`: main AA surface used by LLVM AA queries.
- `matchAccessTags`, `mayBeAccessToSubobjectOf`, `getLeastCommonType`, `createAccessTag`: core struct-path matching logic and generic-tag synthesis.
- `AAMDNodes::{merge, concat, shiftTBAA, shiftTBAAStruct, extendToTBAA, adjustForAccess}`: metadata-composition helpers used when memory accesses are transformed.

Dependencies:
- LLVM AA interfaces: `AliasAnalysis.h`, `MemoryLocation.h`.
- IR metadata/model types: `Metadata.h`, `Constants.h`, `DataLayout.h`, `LLVMContext.h`, `Module.h`.
- Pass plumbing: `InitializePasses.h`, `Pass.h`.
- `SetVector` is used to detect cycles while walking TBAA parent chains.

Integration role:
- Supplies one AA component in LLVM’s alias pipeline; other passes use its `NoAlias` / `NoModRef` answers to enable memory optimization.
- Bridges function-level AA queries with instruction metadata (`!tbaa`, `llvm.errno.tbaa`).
- Supports both pass managers via `TypeBasedAA::run` and `TypeBasedAAWrapperPass`.

Risks:
- Metadata shape is trusted heavily; invalid or cyclic graphs trigger `report_fatal_error` or assertions.
- Old/new format coexistence complicates correctness; branches like `shiftTBAA` explicitly admit incomplete behavior for shifted struct-path metadata.
- `createAccessTag` uses `UINT64_MAX` as synthetic size for generic new-format tags, noted by a TODO as potentially imprecise.
- Conservative fallback is common: missing tags, different roots, sanitizer mode, or disabled flag all degrade precision.

Study notes:
- The key semantic split is scalar “ancestor aliases descendant” vs struct-path “walk field DAG by offset and compare access paths”.
- Immutability metadata feeds both mod/ref masking and `MemoryEffects::none()`.
- `AAMDNodes::adjustForAccess` is important for understanding how transformed loads/stores retain or collapse TBAA information after slicing.
