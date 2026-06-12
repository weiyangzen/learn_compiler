# Research: sources/linux/include/drm/drm_crtc.h

## Purpose
`drm_crtc.h` defines the core CRTC object, mutable CRTC atomic state, CRTC callback table, and legacy modeset request structure. It is the central KMS header for scanout pipeline control: modes, active/enabled state, color management, vblank/page-flip events, CRC capture, and CRTC object registration.

## Important APIs/Data Structures
`struct drm_crtc_state` carries atomic state, including `enable`, `active`, `planes_changed`, `mode_changed`, connector/encoder/plane masks, requested and adjusted modes, color LUT/CTM blobs, background color, target vblank, async flip, VRR, self-refresh, scaling filter, sharpness, completion event, and commit pointer. `struct drm_crtc_funcs` is the driver vtable for reset, legacy cursor/gamma/set_config/page_flip, atomic state duplicate/destroy/property access, registration hooks, CRC configuration, vblank counter/timestamp, and vblank enable/disable. `struct drm_crtc` embeds the KMS object, locks, primary/cursor planes, legacy mode fields, current atomic state, pending commit list, debugfs CRC state, fence timeline data, and self-refresh data. Public helpers include `drm_crtc_init_with_planes()`, `drmm_crtc_init_with_planes()`, `drmm_crtc_alloc_with_planes()`, `drm_crtc_cleanup()`, `drm_crtc_index()`, `drm_crtc_mask()`, `drm_crtc_find()`, CRTC iterators, scaling-filter property creation, clone-mode detection, and sharpness property creation.

## Control Flow
Drivers initialize a CRTC with primary/cursor planes and a `drm_crtc_funcs` table, then the mode config owns it for the device lifetime. Legacy userspace flows through `set_config`, cursor hooks, gamma hooks, and page-flip hooks; atomic userspace assembles `drm_crtc_state`, calls property decode hooks only for driver-private properties, validates through atomic check paths outside this header, and commits with events tracked through `state->event` and `state->commit`. Vblank flow is split between CRTC hooks (`get_vblank_counter`, `enable_vblank`, `disable_vblank`, `get_vblank_timestamp`) and core event helpers referenced in comments. CRC flow is configured through CRTC funcs and stores capture state in `crtc->crc`.

## Dependencies
The header includes modeset locking, mode objects, display modes, `drm_device`, planes, debugfs CRC, and mode config. It forward-declares connectors, framebuffers, files, bridge objects, atomic state, printer, self-refresh data, OF device nodes, and EDID structures.

## Integration Points
It integrates with `drm_mode_config` lists, atomic helpers, bridge-adjusted modes, legacy KMS IOCTLs, DRM properties, vblank/event delivery, debugfs CRC capture, sync fences, and self-refresh helpers. Encoders and planes use `drm_crtc_mask()` and CRTC indices to describe routing constraints.

## Risks
The `enable` versus `active` distinction is subtle: using `active` to reject atomic checks can break DPMS-on expectations. Event delivery has race requirements around vblank counters and timestamps. Legacy fields such as `enabled`, `mode`, `x`, and `y` must not be treated as authoritative by atomic drivers. Incorrect CRTC indices or masks can break encoder/plane routing.

## Test/Build Signals
Compile coverage should catch callback signature mismatches and missing type dependencies. Runtime signals include KMS atomic tests, legacy page-flip/cursor/gamma behavior, vblank timestamp correctness, CRC debugfs reads, and property round-trip tests for scaling and sharpness.
