# Research: sources/linux/drivers/gpu/drm/xe/xe_vram_freq.c

## Purpose
`xe_vram_freq.c` creates read-only sysfs attributes exposing fused HBM/VRAM frequency limits for PVC tiles.

## Important APIs/data structures
- Public entry point is `xe_vram_freq_sysfs_init(struct xe_tile *tile)`.
- Sysfs show methods are `max_freq_show()` and `min_freq_show()`, exported as read-only attributes `max_freq` and `min_freq` under attribute group `freq0`.
- `dev_to_tile()` maps a sysfs device back to its parent tile object.

## Control flow
- Initialization exits with success for non-PVC platforms.
- For PVC, it creates a `memory` kobject under the tile sysfs node, attaches the `freq0` attribute group, and registers a devm cleanup action.
- Show methods build a PCODE mailbox command for fused P0 or PN HBM frequency, call `xe_pcode_read()`, multiply the returned 50 MHz units by 50, and print MHz-like integer output.
- Cleanup removes the sysfs group and drops the kobject reference.

## Dependencies
- Uses Linux sysfs/kobject APIs, DRM managed cleanup, Xe tile sysfs helpers, PCODE mailbox helpers, and Xe device/tile types.
- Depends on PCODE constants for frequency config and HBM domain.

## Integration points
- Called after tile sysfs is ready so entries appear under `device/tile#/memory/freq0/`.
- Provides userspace observability for fused memory frequency limits, not runtime frequency control.

## Risks
- `dev_to_tile()` assumes the kobject hierarchy remains `memory` child under tile sysfs.
- PCODE read failures are returned directly from sysfs show methods.
- Only PVC is supported; future HBM/VRAM platforms need explicit enablement and command validation.

## Test/build signals
- Sysfs creation failures return `-ENOMEM` or `sysfs_create_group()` errors.
- Cleanup is device-managed through `devm_add_action_or_reset()`.
