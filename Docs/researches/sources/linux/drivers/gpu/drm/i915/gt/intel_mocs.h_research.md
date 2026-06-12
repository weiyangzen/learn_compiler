# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_mocs.h

## Purpose
`intel_mocs.h` documents the Memory Object Control State model and exposes initialization functions for GT and engine code.

## Important APIs/Data Structures
- `intel_mocs_init(struct intel_gt *gt)` programs GT/global MOCS and L3CC tables.
- `intel_mocs_init_engine(struct intel_engine_cs *engine)` programs per-engine MOCS and render L3CC after context load/reset where needed.
- `intel_set_mocs_index(struct intel_gt *gt)` stores commonly used table indices in GT state.

## Control Flow
The header describes that Gen9+ batches reference table indices rather than programming cache controls directly. Driver startup and post-reset paths initialize the tables, and context handling preserves context-included portions.

## Dependencies
The header has forward declarations for `intel_engine_cs` and `intel_gt`. The implementation depends on platform tables and MMIO access.

## Integration Points
GT initialization, engine initialization, workaround emission, migration BLTs, and userspace ABI expectations all integrate through this header. The documentation clarifies why tables must be initialized early and consistently.

## Risks
Callers must ensure forcewake/context timing matches the implementation requirements. Failing to initialize MOCS before memory transactions can produce wrong cacheability or coherency. Userspace-visible MOCS indices are not freely renumberable.

## Test/Build Signals
Build coverage comes from GT and engine files including the header. Runtime signals are stable MOCS programming across boot and reset, plus selftest coverage in `selftest_mocs.c`.
