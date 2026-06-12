# Research: sources/linux/drivers/gpu/drm/drm_crtc_helper.c

## Purpose
`drm_crtc_helper.c` implements the deprecated legacy CRTC modeset helper library. It provides default legacy `set_config`, DPMS coordination, mode programming sequences, disable-unused handling, resume restoration, and a small atomic CRTC check helper for simple primary-plane cases.

## Important APIs/Data Structures
- Usage checks: `drm_helper_encoder_in_use()` and `drm_helper_crtc_in_use()`.
- Legacy disable/modeset: `drm_helper_disable_unused_functions()`, `drm_crtc_helper_set_mode()`, `drm_crtc_helper_set_config()`, `drm_helper_force_disable_all()`.
- DPMS/resume: `drm_helper_connector_dpms()` and `drm_helper_resume_force_mode()`.
- Atomic bridge: `drm_crtc_helper_atomic_check()`.
- Routing uses `struct drm_mode_set`, connector encoder pointers, encoder CRTC pointers, and helper callback tables.

## Control Flow
`drm_crtc_helper_set_config()` validates the requested mode set, saves current encoder/connector routing, decides whether the mode or framebuffer changed, chooses encoders for requested connectors, validates CRTC compatibility, then either performs a full mode set through `drm_crtc_helper_set_mode()` or a base update through `mode_set_base`. On failure it restores saved routing and attempts to restore the old mode. `drm_crtc_helper_set_mode()` duplicates and adjusts the mode through encoder/CRTC `mode_fixup`, disables/prepares encoders, prepares the CRTC, calls `mode_set`, programs encoders, commits, and updates timestamp constants.

## Dependencies
The file depends on legacy helper callbacks, DRM connector/encoder/CRTC lists, vblank timestamp helpers, framebuffers, atomic helper check routines, debug logging, and modeset locks. It includes `drm_crtc_helper_internal.h` for private helper declarations.

## Integration Points
Legacy drivers can use `drm_crtc_helper_set_config()` as their `drm_crtc_funcs.set_config` implementation and `drm_helper_connector_dpms()` as connector DPMS handling. New drivers are expected to use atomic helpers instead; this file mainly supports older drivers and transition paths.

## Risks
The helpers mutate legacy connector/encoder/CRTC pointers directly and only restore core routing state on failure, not driver-private bookkeeping. They deliberately violate atomic helper enable/disable guarantees and warn when used with atomic drivers. Locking assumptions are strict and panic paths are special-cased. Missing callbacks such as `mode_set_base` force full modesets.

## Test/Build Signals
Legacy KMS tests should cover encoder selection, routing changes, framebuffer-only flips, full modesets, failure rollback, DPMS ordering on/off, resume restore, and forced disable. Atomic build coverage should still compile `drm_crtc_helper_atomic_check()` and ensure legacy helpers warn rather than silently mixing semantics.
