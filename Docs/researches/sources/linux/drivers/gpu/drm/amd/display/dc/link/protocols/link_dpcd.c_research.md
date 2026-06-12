# Research: sources/linux/drivers/gpu/drm/amd/display/dc/link/protocols/link_dpcd.c

## Purpose
Provides core DPCD read/write wrappers that partition AUX transactions across mandatory DPCD address ranges and expand reads that intersect blocks which must be read atomically.

## Important APIs/Data Structures
- `core_link_read_dpcd()` and `core_link_write_dpcd()` are the exported DPCD accessors.
- `struct dpcd_address_range` models inclusive DPCD address ranges.
- `mandatory_dpcd_partitions[]` partitions DPCD space around LTTPR repeater and FEC regions.
- `mandatory_dpcd_blocks[]` lists address blocks that must be read in one transaction.
- Helpers include `dpcd_get_next_partition_size()`, `dpcd_extend_address_range()`, and `dpcd_reduce_address_range()`.

## Control Flow
Read calls first extend the requested range if it intersects a mandatory block, then loop over one partition-sized AUX read at a time, and finally reduce the data back to the caller's requested buffer. Write calls loop over the same partition boundaries and issue one AUX write per partition. Low-level `internal_link_read_dpcd()` and `internal_link_write_dpcd()` bypass AUX when `link->aux_access_disabled` is set.

## Dependencies
- Includes `link_dpcd.h`, DRM DP helper definitions, and `dm_helpers.h`.
- Calls `dm_helpers_dp_read_dpcd()` and `dm_helpers_dp_write_dpcd()`.
- Uses DPCD constants such as `DP_TRAINING_PATTERN_SET_PHY_REPEATER()`, `DP_FEC_STATUS_PHY_REPEATER()`, and `DP_DPCD_MAX_ADD`.

## Integration Points
- Used throughout DP link training, capability discovery, eDP panel control, and DPIA paths as the common DPCD access layer.
- Encapsulates LTTPR partition handling so higher-level callers can request logical ranges without manually splitting them.

## Risks
- The partition lookup assumes `mandatory_dpcd_partitions[]` covers the complete DPCD space without gaps; a bad table can spin indefinitely.
- The FEC partition entries appear unusual because several start/end expressions use the same LTTPR-specific macro value; boundary mistakes can split transactions incorrectly.
- `dpcd_reduce_address_range()` appears to copy from the caller buffer into the extended buffer when reduction is needed; if unchanged elsewhere, that would fail to return extended-read data to the caller.
- Allocating an extended buffer can fail, and the code only asserts rather than returning an allocation error.

## Test/Build Signals
- No tests are included.
- Build coverage checks DPCD constants and helper signatures.
- Runtime signals include AUX read/write success, link-training DPCD behavior, and any failures around LTTPR capability reads that cross mandatory block boundaries.
