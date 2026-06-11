# Research: sources/llvm-project/llvm/lib/CAS/OnDiskCAS.cpp

Source group: `group-006267-c8e06fb66885`
Grouped report: `Docs/researches/groups/group-006267-c8e06fb66885_research.md`

## `sources/llvm-project/llvm/lib/CAS/OnDiskCAS.cpp`
- Purpose: implements the builtin on-disk `ObjectStore` adapter over `OnDiskGraphDB` or `UnifiedOnDiskCache`.
- Important symbols: `OnDiskCAS` methods `storeImpl()`, `loadIfExists()`, `getID()`, `getReference()`, `isMaterialized()`, `getDataConst()`, `storeFromFile()`, `exportDataToFile()`, `validate()`, `setSizeLimit()`, `getStorageSize()`, `pruneStorageData()`, plus factories `createOnDiskCAS()` and `builtin::createObjectStoreFromUnifiedOnDiskCache()`.
- Dependencies/integration: wraps graph DB object IDs/handles into generic `ObjectRef`/`ObjectHandle`; optimized export path preserves underlying standalone files when possible.
- Risks: handle/ref conversion is opaque integer encoding, so invariants across `OnDiskGraphDB` and `ObjectStore` must remain aligned. Feature availability is gated by `LLVM_ENABLE_ONDISK_CAS`.
- Study notes: this file is mostly adapter glue; real storage format and fault-in behavior live in `OnDiskGraphDB.cpp`.
