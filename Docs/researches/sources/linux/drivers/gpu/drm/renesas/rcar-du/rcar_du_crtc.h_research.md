# Research: sources/linux/drivers/gpu/drm/renesas/rcar-du/rcar_du_crtc.h

## Purpose
`rcar_du_crtc.h` defines the R-Car DU CRTC object, driver-specific CRTC state, conversion helpers, and exported CRTC APIs used by KMS, group, and plane code.

## Important APIs/Data Structures
- `struct rcar_du_crtc` embeds `struct drm_crtc` and stores clocks, MMIO offset, channel index, cached `DSYSR`, vblank/page-flip state, group/CMM/VSP links, CRC source names, and a writeback connector.
- `struct rcar_du_crtc_state` embeds `struct drm_crtc_state`, VSP CRC configuration, and an output bitmask.
- Helpers `to_rcar_crtc()`, `wb_to_rcar_crtc()`, and `to_rcar_crtc_state()` convert from DRM base objects.
- Public functions are `rcar_du_crtc_create()`, `rcar_du_crtc_finish_page_flip()`, and `rcar_du_crtc_dsysr_clr_set()`.

## Control Flow
- This header has no executable flow, but its state fields drive CRTC setup, atomic commits, IRQ completion, and writeback/CRC integration in `rcar_du_crtc.c`.

## Dependencies
- Includes Linux mutex/spinlock/waitqueue headers, DRM CRTC/writeback headers, and `media/vsp1.h`.
- Forward-declares local DU group, CMM, and VSP structures.

## Integration Points
- Included by `rcar_du_drv.h`, `rcar_du_crtc.c`, `rcar_du_group.c`, and `rcar_du_kms.c`.
- Forms the common CRTC state contract for atomic check/commit and VSP CRC configuration.
- Links each CRTC to a group, optional CMM, optional VSP pipeline, and writeback connector.

## Risks
- Synchronization fields have specific lock ownership expectations: event lock for page-flip event, `vblank_lock` for vblank counters, and wait queues for completion.
- Hardware index and software index differ on SoCs with sparse channel masks; users must not assume array index equals DU channel index.

## Test/Build Signals
- Build validation comes from all DU core objects using the same structure layout.
- Runtime validation includes clean page-flip completion, vblank waits, CMM routing, VSP CRC source enumeration, and writeback setup.
