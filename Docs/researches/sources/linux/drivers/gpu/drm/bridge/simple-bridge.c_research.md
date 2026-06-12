# Research: sources/linux/drivers/gpu/drm/bridge/simple-bridge.c

## Purpose
`simple-bridge.c` implements a generic DRM bridge for simple external display adapters that mostly need power sequencing, optional input timing metadata, and delegation to a downstream bridge. It covers DACs and HDMI/composite adapters identified by device tree compatibles, and it can create a DRM connector unless the upstream encoder asks for bridge-only attachment.

## Important APIs/Data Structures
- `struct simple_bridge_info` holds optional `drm_bridge_timings` and a DRM connector type.
- `struct simple_bridge` embeds `struct drm_bridge`, `struct drm_connector`, the matched info, an optional `vdd` regulator, and an optional enable GPIO.
- `simple_bridge_bridge_funcs` provides `.attach`, `.enable`, and `.disable`.
- `simple_bridge_con_funcs` and `simple_bridge_con_helper_funcs` provide connector detect, fill modes, atomic state helpers, and `get_modes`.
- `simple_bridge_match` maps device-tree compatibles such as `dumb-vga-dac`, `adi,adv7123`, `ti,ths8134`, and HDMI adapter compatibles to connector types and timing tables.

## Control Flow
Probe allocates the bridge with `devm_drm_bridge_alloc`, retrieves match data, finds the downstream bridge from OF graph port 1, obtains optional `vdd` and `enable` resources, copies the OF node and timing pointer into the bridge, and registers it with `devm_drm_bridge_add`. Attach first attaches the downstream bridge with `DRM_BRIDGE_ATTACH_NO_CONNECTOR`; if the caller did not pass that flag, the driver initializes its own connector with the next bridge DDC pointer and attaches it to the encoder. Enable turns on the optional regulator and drives the enable GPIO high; disable drives GPIO low and disables the regulator. Mode discovery delegates EDID reads to the next bridge when supported, falls back to no-EDID modes up to 1920x1200, and marks 1024x768 preferred.

## Dependencies
This file depends on DRM bridge, connector, EDID, atomic helper, and probe helper APIs; Linux GPIO and regulator consumers; platform-device and OF graph helpers. It assumes a downstream bridge exists and that optional power resources can be managed through devm helpers.

## Integration Points
The driver integrates into platform-driver probing through `module_platform_driver(simple_bridge_driver)`. It participates in DRM bridge chains through `bridge.next_bridge`, propagates EDID/DDC through the downstream bridge, and exposes connector types expected by userspace. Device tree selects behavior through compatible strings and graph connections.

## Risks
The driver returns `-EINVAL` when the OF graph lacks a remote port-1 node and defers when the next bridge has not probed. Regulator enable failures are logged but do not abort bridge enable, so a panel may remain blank without a hard failure path. Connector creation uses the next bridge DDC pointer and detect callback, so downstream bridge behavior directly affects mode enumeration. New compatibles need correct connector type and timing metadata or they may advertise wrong electrical sampling constraints.

## Test/Build Signals
Build coverage comes from the DRM bridge subsystem and the platform driver compiled with its Kconfig symbol in the parent bridge directory. Runtime signals include probe deferral/debug messages for missing downstream bridges, regulator/GPIO dev_err_probe failures, EDID fallback logging, and connector mode enumeration through DRM helpers.
