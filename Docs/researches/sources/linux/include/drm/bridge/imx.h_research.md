# Research: sources/linux/include/drm/bridge/imx.h

## Purpose
This small header declares the i.MX DRM legacy bridge helper. It gives i.MX display pipeline code a managed way to create a legacy DRM bridge from a device-tree node and bridge type.

## Important APIs/data structures
- `devm_imx_drm_legacy_bridge(struct device *dev, struct device_node *np, int type)` returns a managed `struct drm_bridge *`.
- The file forward declares `struct device`, `struct device_node`, and `struct drm_bridge`.

## Control flow
Callers pass their device, a device-tree node, and a legacy bridge type. The implementation allocates/registers a bridge with devres-managed lifetime so teardown follows the parent device automatically.

## Dependencies
The API depends on Linux device/devres semantics, Open Firmware device nodes, and DRM bridge objects. The header itself avoids heavy includes by forward declaring all referenced types.

## Integration points
i.MX display drivers use this helper when connecting older display blocks into modern DRM bridge chains. Device-tree topology data supplies the node, while DRM bridge attach code consumes the returned bridge.

## Risks
The `type` argument is an untyped integer, so callers must agree with the implementation's bridge-type namespace. A missing or wrong device-tree node can produce late pipeline failures. Because this is legacy support, behavior may differ from newer bridge bindings.

## Test/build signals
Build signals are i.MX drivers compiling against the declaration and linking the helper. Runtime signals include successful bridge creation from the target node and successful bridge-chain attach during display pipeline initialization.
