# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_migrate.c

## Purpose
`intel_migrate.c` implements GPU-assisted memory copy and clear for GEM backing stores, especially LMEM and Flat-CCS cases. It creates a special pinned copy-engine context with a migration PPGTT that exposes page-table memory to the GPU, then emits inline PTE updates followed by BLT copy/clear commands.

## Important APIs/Data Structures
- `intel_migrate_init()`/`intel_migrate_fini()` create and destroy the pinned migration context.
- `intel_migrate_create_context()` creates per-operation contexts sharing the pinned migration VM.
- `intel_migrate_copy()` and `intel_context_migrate_copy()` migrate scatterlists between system/local memory with PAT and LMEM flags.
- `intel_migrate_clear()` and `intel_context_migrate_clear()` clear scatterlist ranges to a value.
- Internal `struct insert_pte_data` tracks migration VM offsets, while `struct sgt_dma` iterates DMA segments.
- `CHUNK_SZ` is 8 MiB, bounding non-preemptible PTE-update plus BLT windows.

## Control Flow
Initialization finds a copy engine, builds `migrate_vm()`, allocates fixed virtual windows per copy-engine instance, and maps page-table pages into that same VM so command streams can rewrite PTEs. Copy flow creates/pins a migration context, emits `MI_ARB_ON_OFF` to disable arbitration, writes PTEs for source and destination scatterlist chunks, flushes/invalidate, emits a generation-appropriate BLT copy, handles Flat-CCS copy/overwrite when needed, adds the request, and repeats until all bytes and CCS bytes are consumed. Clear flow is similar but maps one destination window, emits a color/fast-color BLT, and for zeroed LMEM Flat-CCS copies memory state into the CCS surface. Each loop returns the latest request through `out`.

## Dependencies
The file depends on copy-engine support, `intel_context`, `i915_request`, ring emission, GGTT/PPGTT VM callbacks, GEM LMEM flags, PAT/MOCS indices, scatterlist DMA metadata, GPU command encodings, and Flat-CCS definitions.

## Integration Points
TTM/GEM migration and memory clearing paths call the public migrate APIs. `intel_gt` owns `gt->migrate.context`. `intel_mocs.c` provides `gt->mocs.uc_index` used in BLT command fields. `intel_gtt.h` callback contracts are essential for migration VM allocation, page-table walking, and PTE encoding.

## Risks
The PTE update and BLT must remain non-preemptible; otherwise another migration context can overwrite the shared PTE window. Scatterlist length mismatches, incorrect 64K compact page-table alignment, or bad Flat-CCS size calculations can corrupt memory. The code assumes copy engines support MI arbitration control, MI_STORE_DATA_IMM PTE writes, and BLT commands. Error handling still submits partial requests so callers must inspect returned errors and fences.

## Test/Build Signals
Build requires command definitions for copy/clear BLTs and Flat-CCS. Runtime signals include successful LMEM<->SMEM migration, LMEM clears, parallel copy-engine operation, and absence of PTE alignment warnings. Conditional selftest coverage is included through `selftest_migrate.c`.
