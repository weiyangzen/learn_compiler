# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_migrate.h

## Purpose
`intel_migrate.h` declares the public GPU migration and clear API for GT memory management.

## Important APIs/Data Structures
- `intel_migrate_init()` and `intel_migrate_fini()` manage the GT-level migration service.
- `intel_migrate_create_context()` creates a migration context using the shared migration VM.
- `intel_migrate_copy()` and `intel_context_migrate_copy()` submit GPU copies between source and destination scatterlists with PAT and LMEM metadata.
- `intel_migrate_clear()` and `intel_context_migrate_clear()` submit GPU clears for scatterlists.
- Forward declarations cover `dma_fence`, dependencies, requests, WW contexts, GT, and scatterlists.

## Control Flow
The API supports two entry styles: GT-level helpers create/pin a temporary context around the operation, while context-level helpers operate on a caller-supplied migration context. Both return the request through `out` so callers can wait, chain dependencies, or track asynchronous completion.

## Dependencies
The header depends on `intel_migrate_types.h` and Linux types. The implementation depends on i915 request/dependency and scatterlist infrastructure.

## Integration Points
GEM object migration, LMEM eviction/restore, and object clear paths use this API. Callers pass `i915_deps` to order migration behind existing fences and receive an `i915_request` for downstream synchronization.

## Risks
Callers must initialize `struct intel_migrate` before use and handle `-ENODEV` on platforms without a migration context. PAT indices and LMEM booleans must match the scatterlist backing memory or GPU PTEs will have wrong cacheability/local-memory bits. `out` ownership must be respected by putting returned requests when done.

## Test/Build Signals
Build coverage comes from GEM/TTM migration users. Runtime signals include successful copy/clear requests and valid returned fences. `selftest_migrate.c` exercises the implementation when i915 selftests are enabled.
