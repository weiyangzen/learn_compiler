# Research: sources/llvm-project/llvm/include/llvm/IR/ModuleSummaryIndex.h

Source group: `group-006216-c3638583c681`
Grouped report: `Docs/researches/groups/group-006216-c3638583c681_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/ModuleSummaryIndex.h`
Purpose: core ThinLTO/module-summary data model. It defines the combined/per-module index used for importing, internalization, liveness, type metadata, memprof, CFI, and callgraph traversal.

- Important symbols: `CalleeInfo` encodes hotness/tail-call bits; `ValueInfo` is the GUID-backed handle into `GlobalValueSummaryMapTy`; `GlobalValueSummary` is the base class with `GVFlags`; derived summaries are `AliasSummary`, `FunctionSummary`, and `GlobalVarSummary`.
- `FunctionSummary` carries call edges, instruction counts, function attribute flags, type metadata/devirt info, parameter access summaries, and optional memprof callsite/allocation summaries. `GlobalVarSummary` adds readonly/writeonly/constant/vtable metadata.
- `ModuleSummaryIndex` owns global summary storage, module-path hashes, type-id summaries, CFI symbol indexes, stack-id tables, and multiple phase-state flags such as `WithGlobalValueDeadStripping`, `WithAttributePropagation`, `WithInternalizeAndPromote`, and split/unified LTO markers.
- Dependencies: heavy use of LLVM ADTs (`DenseMap`, `SmallVector`, `StringMap`, `PointerIntPair`), IR types (`GlobalValue`, `Module`, `ConstantRange`), and graph utilities (`GraphTraits`) to model callgraph/SCC traversal.
- Integration role: this is the ABI-facing contract between summary construction, bitcode/YAML serialization, ThinLTO thin-link analysis, and backends consuming import/internalization/devirt/memprof decisions.
- Risks: many invariants are only asserted, not enforced structurally: `ValueInfo` special keys and `HaveGVs` mode must not mix incorrectly; alias summaries may temporarily point at null aliasees; summary flags become phase-dependent, so consumers must respect `with*` markers before trusting liveness/readonly/DSOLocal/localness semantics.
- Study notes: track the distinction between GUID, original-name GUID, `GV` pointer, and `Name` string; also note that `std::map` is chosen intentionally for pointer stability because `ValueInfo` stores pointers into map nodes.
