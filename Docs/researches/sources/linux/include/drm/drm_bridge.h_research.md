# Research: sources/linux/include/drm/drm_bridge.h

## Purpose
This header defines the DRM bridge abstraction for display pipeline components between encoders and connectors, such as transcoders, panels, HDMI/DP bridges, and signal converters. It provides chain management, atomic bridge state, mode validation, bus format negotiation, HPD, EDID, HDMI infoframe, audio, CEC, panel bridge, OF lookup, and debugfs interfaces.

## Important APIs/data structures
- `enum drm_bridge_attach_flags` currently exposes `DRM_BRIDGE_ATTACH_NO_CONNECTOR`.
- `struct drm_bridge_funcs` is the main callback table. It covers attach/detach/destroy, mode validation/fixup, legacy and atomic enable/disable sequencing, atomic state lifecycle, bus format negotiation, atomic check, detect/get_modes/edid, HPD, HDMI infoframe/audio/CEC, DP audio, and debugfs.
- `struct drm_bridge_timings` describes input bus flags and timing constraints.
- `enum drm_bridge_ops` advertises optional detect, EDID, HPD, modes, HDMI, audio, CEC, HDR, and SPD support.
- `struct drm_bridge` embeds `drm_private_obj` for atomic bridge state, chain/list nodes, refcounting, device-tree/I2C fields, output type/capability flags, HDMI metadata, audio/CEC settings, HPD callback state, and an owned `next_bridge` reference.
- Helper APIs manage bridge allocation, add/remove, attach, refcounts, chain traversal, chain mode/atomic sequencing, HPD, EDID/mode probing, panel bridge wrapping, OF bridge lookup, and debugfs.

## Control flow
Bridge drivers allocate and add a bridge, then an encoder attaches it into a chain. Mode probing flows through detect, EDID, and get_modes on the appropriate bridge. Atomic checks run bridge callbacks in reverse chain order, including bus format selection. Commit sequencing disables from downstream-sensitive order, then reenables with pre-enable/enable callbacks; atomic callbacks supersede deprecated legacy callbacks. HPD callbacks notify the connector or bridge user when status changes.

## Dependencies
The header includes cleanup/list/mutex support and DRM atomic, encoder, mode object, and modes headers. It references connector, panel, EDID, HDMI codec, I2C, CEC, device-tree, debugfs, and media bus format concepts.

## Integration points
Bridge chains connect encoders to connectors and are consumed by atomic helpers, bridge connector helpers, panel bridge code, HDMI connector glue, audio codec registration, CEC support, and OF graph discovery. Bridge state is integrated into the atomic private object system.

## Risks
Callback contracts are strict: `mode_valid()` must only check invariant limits, `atomic_check()` must not touch persistent state, and bus format arrays must be kmalloc-owned for caller freeing. Mixed legacy and atomic callbacks can lead to skipped hooks. Refcounting around hot-unplug, `next_bridge`, and scoped iterators must be respected. HDMI/audio/CEC ops flags require matching mandatory callbacks, and only limited bridge combinations are supported in one chain.

## Test/build signals
Build coverage comes from bridge drivers, panel bridge, and connector helper code. Runtime signals include bridge chain attach/remove, hot-unplug, EDID/mode probing, atomic enable/disable order, bus format negotiation, HDMI infoframe programming, audio codec callbacks, CEC initialization, and debugfs bridge parameter output.
