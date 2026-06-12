# Research: sources/linux/drivers/gpu/drm/bridge/aux-bridge.c

## Purpose
This file implements a minimal auxiliary-bus-backed transparent DRM bridge. It lets a provider create a simple bridge device that occupies a place in a bridge chain and forwards attachment to the next bridge found in device tree.

## Important APIs/Data Structures
- `drm_aux_bridge_register(struct device *parent)` is the exported provider API.
- `struct drm_aux_bridge_data` stores the DRM bridge, next bridge, and device pointer.
- `drm_aux_bridge_funcs` implements only `.attach`.
- A global IDA allocates unique auxiliary-device IDs.
- The auxiliary driver matches `KBUILD_MODNAME ".aux_bridge"`.

## Control Flow
Registration allocates an `auxiliary_device`, allocates an ID, names it `aux_bridge`, sets parent/release/of-node data, initializes and adds it to the auxiliary bus, and registers a devm cleanup action. The auxiliary driver's probe allocates bridge data, resolves the next bridge from endpoint 0, marks the bridge as passthrough for interlace and YCbCr 4:2:0, and adds it with devm cleanup.

During bridge attach, the bridge requires `DRM_BRIDGE_ATTACH_NO_CONNECTOR` and then attaches the encoder to the next bridge with the current bridge as previous.

## Dependencies
- Linux auxiliary bus, IDA, OF node, module, and devm APIs.
- DRM bridge APIs and public `drm/bridge/aux-bridge.h`.

## Integration Points
- Used by drivers that need a bridge-chain placeholder without implementing signal conversion.
- Device-tree bridge lookup via `devm_drm_of_get_bridge()` connects this transparent bridge to its downstream bridge.
- Exported `drm_aux_bridge_register()` is the creation hook for parent devices.

## Risks
- The bridge deliberately supports no connector creation; attach without `DRM_BRIDGE_ATTACH_NO_CONNECTOR` fails.
- If endpoint 0 does not resolve to a bridge, probe defers or fails.
- Lifetime is split between auxiliary-device release and devm cleanup, so ID and OF node references must be balanced.

## Test/Build Signals
- Build requires auxiliary bus and DRM bridge support.
- Runtime success is an auxiliary device named `aux_bridge`, successful downstream bridge lookup, and clean bridge attach.
- Errors surface through auxiliary device init/add failures or bridge lookup probe errors.
