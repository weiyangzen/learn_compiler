# Research: sources/linux/drivers/gpu/drm/xe/xe_tile_sriov_vf.h

## Purpose
Declares VF tile self-configuration accessors for GGTT and LMEM.

## Important APIs/Data Structures
The API exposes get/store pairs for GGTT size, GGTT base, and LMEM size using `struct xe_tile`.

## Control Flow
VF setup and migration fixup code stores new provisioning values, and tile/GGTT/VRAM users query them later.

## Dependencies
Uses Linux integer types and forward-declares `xe_tile`.

## Integration Points
Included by VF provisioning, tile, and GGTT migration recovery code.

## Risks
The header does not express VF-only preconditions; the implementation asserts VF mode.

## Test/Build Signals
Compile VF users and validate accessors return stored values across provisioning and migration fixups.
