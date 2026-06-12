# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_top/dml2_top_soc15.h

## Purpose

This header declares the SOC15 top-level initialization and MCache helper API for DML2.1.

## Important APIs/Data Structures

- `dml2_top_soc15_initialize_instance` initializes a DML2 instance for SOC15/DCN4-family projects.
- `dml2_top_mcache_calc_mcache_count_and_offsets` computes per-plane MCache allocations.
- `dml2_top_mcache_assign_global_mcache_ids` assigns hardware-visible cache IDs across allocations.
- `dml2_top_mcache_validate_admissability` validates that pipe viewports can be served by the computed cache slices.
- `dml2_top_soc15_build_mcache_programming` converts MCache allocations and pipe viewport ranges into per-pipe register programming.

## Control Flow

- The top interface calls SOC15 initialization for supported projects.
- Optimization code calls the MCache helpers during check/build mode flows, then final programming calls `dml2_top_soc15_build_mcache_programming` when register programming is needed.

## Dependencies

- Includes `dml2_internal_shared_types.h`, which defines initialization and MCache parameter structs plus `struct dml2_instance`.

## Integration Points

- Consumed by `dml2_top_interfaces.c` for project dispatch.
- Implemented by `dml2_top_soc15.c`.
- MCache helper declarations can be used by other top-level or wrapper code that needs the same allocation/programming sequence.

## Risks

- The header exposes SOC15-specific helpers; using them outside a correctly initialized SOC15 `dml2_instance` will not provide valid scratch/component state.
- The spelling `validate_admissability` is part of the API and must remain consistent with the implementation and callers.

## Test/Build Signals

- Build signal: declarations match definitions in `dml2_top_soc15.c`.
- Link signal: consumers of MCache helper APIs resolve against the SOC15 implementation.
