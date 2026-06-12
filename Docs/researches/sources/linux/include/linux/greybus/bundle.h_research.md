# Research: sources/linux/include/linux/greybus/bundle.h

## Purpose
This header defines Greybus bundles, which group one or more CPorts on an interface into a function that can bind to a Greybus driver.

## Important APIs/Data Structures
`struct gb_bundle` embeds a `device`, points to its `gb_interface`, stores bundle id/class/version fields, CPort descriptors, connection list, state pointer, and interface list linkage. Lifecycle functions create, add, destroy, and convert from device. Runtime PM wrappers manage get/put and autosuspend.

## Control Flow
Manifest parsing creates bundle objects from bundle descriptors, adds them as devices, and attaches connections for listed CPorts. Function drivers bind through the Greybus bus. Runtime PM wrappers acquire the bundle device before protocol operations and mark it idle afterward.

## Dependencies
The header depends on device model, list heads, runtime PM, Greybus interface and descriptor types, and `CONFIG_PM` for active PM wrappers.

## Integration Points
Greybus drivers receive `gb_bundle` in probe/disconnect. Connection creation links connections to `bundle->connections`. Interface teardown walks `interface->bundles` through `links`.

## Risks
The PM get wrapper must undo failed `pm_runtime_get_sync()` with `pm_runtime_put_noidle()`. Bundle IDs use `U8_MAX` as none, so manifest IDs must not collide with `BUNDLE_ID_NONE`.

## Test/Build Signals
Build signals include PM enabled and disabled. Runtime signals include bundle device creation from manifests, driver binding, connection list management, and balanced runtime PM references during protocol operations.
