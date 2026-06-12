# Research: sources/linux/drivers/gpu/drm/sti/sti_mixer.h

## Purpose
`sti_mixer.h` defines the STi mixer object embedded in DRM CRTCs and declares mixer register-control helpers used by CRTC code.

## Important APIs/Data Structures
`struct sti_mixer` holds device, register base, mixer ID, embedded `struct drm_crtc`, and status. `enum sti_mixer_status` tracks ready, disabling, and disabled states. `to_sti_mixer()` converts a CRTC pointer to the containing mixer. Public helpers cover string conversion, create, plane status/depth, active video area, background status, and debugfs init. Constants define main/aux IDs and six depth levels.

## Control Flow
The header has no executable flow. It defines the state transitions and helper entry points implemented in `sti_mixer.c` and orchestrated by `sti_crtc.c`.

## Dependencies
It includes DRM CRTC, debugfs, and file headers, plus local plane declarations.

## Integration Points
`sti_compositor.c` creates mixers and uses their embedded CRTCs. `sti_crtc.c` manipulates mixer status and calls register helpers. TVOUT and DVO use mixer identity to choose main/aux output routing or clock parents.

## Risks
Embedding `struct drm_crtc` makes object lifetime tied to mixer allocation. The `to_sti_mixer()` macro assumes every CRTC passed to STi paths is embedded in a mixer.

## Test/Build Signals
Compile signals are type consistency across CRTC, compositor, TVOUT, and DVO. Runtime signals are stable main/aux mixer IDs, CRTC cleanup without invalid container conversions, and debugfs dumps for both mixers.
