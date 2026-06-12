# Research: sources/linux/drivers/gpu/drm/sti/sti_mixer.c

## Purpose
`sti_mixer.c` implements mixer register programming for active video area, background color/status, layer enable bits, and plane z-order/depth. It also provides mixer identification and debugfs dumps.

## Important APIs/Data Structures
Public functions are `sti_mixer_to_str()`, `sti_mixer_debugfs_init()`, `sti_mixer_set_background_status()`, `sti_mixer_set_plane_depth()`, `sti_mixer_active_video_area()`, `sti_mixer_set_plane_status()`, and `sti_mixer_create()`. Mixer registers include control, background, active-video area, crossbar/depth, and matrix registers. The module parameter `bkgcolor` sets the RGB background.

## Control Flow
Creation allocates a `struct sti_mixer`, assigns device/registers/id, and returns it for CRTC embedding. `sti_mixer_active_video_area()` converts DRM mode coordinates through VTG helpers, programs active-area and background-area registers, writes background color, and enables background. `sti_mixer_set_plane_depth()` maps STi plane descriptors to crossbar IDs, removes prior depth assignment if found, and writes the desired normalized zpos slot. `sti_mixer_set_plane_status()` maps a plane descriptor to a layer mask and sets/clears the mixer control bit.

## Dependencies
The file depends on DRM debug/print APIs, Linux module parameters, seq_file debugfs, local compositor/mixer/plane/VTG helpers, and MMIO accessors.

## Integration Points
CRTC mode set programs active area through this file. CRTC atomic flush calls depth/status helpers for all updated/disabling planes. Compositor debugfs initialization registers mixer debug dumps.

## Risks
Depth programming assumes normalized zpos is within `GAM_MIXER_NB_DEPTH_LEVEL`. Unknown plane descriptors return errors. Background color is a global module parameter, so it affects all mixer instances.

## Test/Build Signals
Runtime signals include correct layer enable bits in debugfs, z-order reflected in `GAM_MIXER_CRB`, background visible when no planes cover the area, and no "Can't find layer mask" errors during atomic commits.
