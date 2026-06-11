# Research: sources/llvm-project/llvm/benchmarks/GetIntrinsicInfoTableEntriesBM.cpp

Source group: `group-006140-77b9998f63f5`
Grouped report: `Docs/researches/groups/group-006140-77b9998f63f5_research.md`

## `sources/llvm-project/llvm/benchmarks/GetIntrinsicInfoTableEntriesBM.cpp`
- Purpose: benchmarks retrieval of intrinsic IIT signature descriptors for every intrinsic ID.
- Important symbols/configuration: `SmallVector<IITDescriptor> Table`; loop from `ID = 1` to `< num_intrinsics`; `Table.clear()` before `getIntrinsicInfoTableEntries(ID, Table)` to reuse capacity.
- Dependencies: Google Benchmark, `llvm/ADT/SmallVector.h`, `llvm/IR/Intrinsics.h`.
- Integration role: measures table-driven intrinsic metadata expansion performance, which matters in intrinsic handling and verification paths.
- Risks: the benchmark measures aggregate full-table traversal rather than hotspot-specific IDs; small-vector reuse intentionally hides allocation cost after warmup.
- Study notes: good example of benchmarking API cost while controlling container growth side effects.
