# Research: sources/linux/drivers/gpu/drm/renesas/rcar-du/rcar_du_group.h

## Purpose
`rcar_du_group.h` defines the private group object used to model DU semi-global resources shared across up to two CRTCs and their hardware planes.

## Important APIs/Data Structures
- `struct rcar_du_group` stores device pointer, plane array, plane count, MMIO offset, group index, channel mask, CRTC count, use count, CMM mask, mutex, DPTSR plane association mask, restart flag, and current routing state.
- Exports read/write, get/put, start/stop, restart, group routing, and DPAD0/VSP1 routing APIs.
- Includes `rcar_du_plane.h` because groups own `struct rcar_du_plane planes[RCAR_DU_NUM_KMS_PLANES]`.

## Control Flow
- No executable flow beyond declarations; implementation lives in `rcar_du_group.c`.
- State fields are mutated during KMS initialization, CRTC enable/disable, plane atomic updates, and group routing updates.

## Dependencies
- Includes Linux mutex support and local plane definitions.
- Forward-declares `struct rcar_du_device`.

## Integration Points
- Used by CRTC, KMS, plane, and driver structures.
- Defines the shared lock protecting DPTSR and restart-sensitive routing state.

## Risks
- `use_count` and hardware setup are tied to DRM mode-config lock assumptions in implementation.
- Plane and CRTC association state is shared by multiple atomic paths; lock discipline is necessary to avoid racy register programming.

## Test/Build Signals
- Build coverage comes from all R-Car DU core objects.
- Runtime validation includes multi-plane allocation, dual-channel groups, restart paths, and CMM mask setup.
