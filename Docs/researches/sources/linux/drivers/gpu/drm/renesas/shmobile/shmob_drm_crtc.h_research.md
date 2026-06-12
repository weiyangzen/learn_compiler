# Research: sources/linux/drivers/gpu/drm/renesas/shmobile/shmob_drm_crtc.h

## Purpose
This header defines SH-Mobile CRTC and legacy connector private structures and declares CRTC, encoder, and connector creation APIs.

## Important APIs and Data Structures
`struct shmob_drm_crtc` embeds `struct drm_crtc`, pending vblank event storage, and a flip wait queue. `struct shmob_drm_connector` embeds `struct drm_connector`, a selected encoder, and a fixed `videomode` pointer for platform-data panels. Declared functions cover CRTC creation, page-flip completion, encoder creation, and connector creation.

## Control Flow
The header contains declarations only. The C implementation owns atomic, legacy page-flip, and connector behavior.

## Dependencies
It depends on DRM CRTC, connector, and encoder headers plus Linux wait queues and videomode definitions.

## Integration Points
The top-level SH-Mobile device embeds `struct shmob_drm_crtc` and `struct drm_encoder`; KMS and IRQ paths call the declared functions.

## Risks
The CRTC stores a single pending event, so page-flip code must reject concurrent flips. Legacy connector state is separate from modern bridge connector paths, increasing compatibility complexity.

## Test and Build Signals
Compile coverage comes from driver, CRTC, and KMS files. Runtime evidence is single pending event behavior and correct fixed-mode connector creation for platform-data systems.
