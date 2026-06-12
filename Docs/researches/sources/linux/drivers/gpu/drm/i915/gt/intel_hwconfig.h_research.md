# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_hwconfig.h

## Purpose
`intel_hwconfig.h` defines the minimal public interface for GT hardware configuration blobs. It lets GT initialization request a GuC-provided hardware configuration buffer and later release it.

## Important APIs/Data Structures
- `struct intel_hwconfig` stores `size` and `ptr` for an opaque hardware-configuration blob.
- `intel_gt_init_hwconfig(struct intel_gt *gt)` initializes the blob when available.
- `intel_gt_fini_hwconfig(struct intel_gt *gt)` releases any allocated backing.

## Control Flow
The header is declarative only. GT initialization owns the lifecycle: it calls init, stores data in `gt->info.hwconfig`, and calls fini during teardown. Consumers treat the blob as opaque typed data and must check `size`/`ptr` availability.

## Dependencies
The file depends only on `linux/types.h` and a forward declaration of `struct intel_gt`. The implementation is outside this file, in the GuC hardware configuration path.

## Integration Points
`intel_gt_types.h` embeds `struct intel_hwconfig` in GT info, GT initialization invokes the init/fini functions, and query code can expose the blob to userspace. The direct implementation dependency is the GuC hardware configuration provider.

## Risks
Because the blob is opaque, versioning and bounds checks are handled elsewhere. Callers must not assume `ptr` is non-NULL or that `size` is stable across unsupported platforms. Mismatched init/fini can leak memory or expose stale configuration data.

## Test/Build Signals
Build coverage comes from GT, GuC, and query compilation. Runtime signals include successful GuC HWConfig discovery, query responses with expected blob sizes, and clean teardown without leaks.
