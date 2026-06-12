# Research: sources/linux/drivers/gpu/drm/bridge/analogix/analogix_dp_core.h

## Purpose
This header defines the private data model and register-layer API surface for the reusable Analogix DP core driver. It is the contract between `analogix_dp_core.c` and `analogix_dp_reg.c`.

## Important APIs/Data Structures
- Constants define polling counts and timeouts for link training, PLL lock, and PSR polling.
- DPCD helper macros extract enhanced-frame support, lane count, voltage swing, and pre-emphasis fields.
- Enums model lane counts, link-training states, voltage/pre-emphasis levels, training patterns, color formats, M/N mode, timing source, analog power blocks, and HPD IRQ types.
- `struct video_info` stores mode-derived color, sync, interlace, and platform maximum link settings.
- `struct link_train` stores current link rate, lane count, training lane requests, and retry counters.
- `struct analogix_dp_device` aggregates DRM bridge/connector/AUX, platform data, MMIO base, clock, PHY, IRQ, HPD GPIO, runtime flags, and PSR/fast-train state.
- Function prototypes expose MMIO primitives implemented in `analogix_dp_reg.c`.

## Control Flow
The header has no runtime flow, but it defines the states and operations that the core link-training and bridge lifecycle code moves through. `analogix_dp_core.c` mutates `link_train.lt_state` through START, CLOCK_RECOVERY, EQUALIZER_TRAINING, FINISHED, and FAILED while calling the register-layer functions declared here.

## Dependencies
- DRM DP helper, CRTC, and bridge declarations.
- Forward declaration for GPIO descriptors.
- Public platform data from `drm/bridge/analogix_dp.h` is referenced through pointers in the device struct.

## Integration Points
- Included by both core and register implementation files.
- Register-layer prototypes let the core stay mostly policy-oriented while `analogix_dp_reg.c` owns MMIO details.
- Device fields are populated by platform probe, used by bridge callbacks, and shared with AUX/IRQ/runtime PM paths.

## Risks
- The central device struct is shared across many subsystems; field lifetime and power-state assumptions are important.
- Enum values are written directly or indirectly into registers, so accidental renumbering can change hardware programming.
- Timeout constants shape training and HPD behavior and may be board-sensitive.

## Test/Build Signals
- Compile-time validation catches prototype mismatches between core and register files.
- Runtime validation is indirect through successful bridge enable, link training, video output, AUX transfers, and PSR transitions.
