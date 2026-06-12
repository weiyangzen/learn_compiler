# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_sa_media.h

## Purpose
`intel_sa_media.h` declares the standalone media GT setup entry point.

## Important APIs/data structures
- Forward declaration: `struct intel_gt`.
- `intel_sa_mediagt_setup(struct intel_gt *gt, phys_addr_t phys_addr, u32 gsi_offset)` prepares a media GT using a physical address and GSI MMIO offset.

## Control flow
The header has no executable flow. Callers include it to invoke media GT setup during device initialization.

## Dependencies
It includes `<linux/types.h>` for `phys_addr_t` and `u32`.

## Integration points
This header connects platform discovery or GT initialization code with the implementation in `intel_sa_media.c`.

## Risks
The interface does not encode ownership details; callers must pass a valid, zeroed or otherwise prepared `struct intel_gt`, a correct physical base, and a correct `gsi_offset`.

## Test/build signals
There are no local tests. Compilation of callers and the implementation validates the declaration.
