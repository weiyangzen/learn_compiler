# Research: sources/linux/drivers/gpu/drm/amd/display/dc/inc/link_hwss.h

## Purpose
`link_hwss.h` defines link hardware sequencing hooks. It is a private interface for coordinating stream encoders, link encoders, DP link output, audio packets, test patterns, lane settings, and MST allocation table updates.

## Important APIs/Data Structures
`link_hwss_ext` contains optional extension callbacks for HPO/DP behaviors such as hblank symbol width, throttled VCP size, DP link output enable, DP test pattern, lane settings, and stream allocation table updates. `link_hwss` embeds `ext` and requires core callbacks for stream encoder setup/reset/attribute setup, link output disable, audio output setup, and audio packet enable/disable.

## Control Flow
Link enable sequencing calls stream setup, stream attributes, link output enable, optional DP lane/test/allocation programming, and audio setup. Link disable uses stream reset or link output disable and audio packet shutdown. Optional extension callbacks must be checked when the caller expects unsupported features.

## Dependencies
The header includes basic DP, signal, graphics-object, and fixed-point types while forward-declaring core DC link/resource/pipe/audio structures.

## Integration Points
`resource.h` exposes `get_link_hwss`, and link service/hardware sequence code uses the returned hooks to apply ASIC-specific link programming without exposing lower-level link component headers.

## Risks
The comment explicitly distinguishes optional extension callbacks from mandatory core callbacks. Failing to guard optional callbacks can crash on older paths; failing to initialize mandatory callbacks indicates a broken link sequence implementation.

## Test/Build Signals
Build signals include link HWSS initializer completeness. Runtime signals include correct stream encoder setup, DP link enable/disable, MST allocation changes, audio packet state, lane settings, and DP test patterns.
