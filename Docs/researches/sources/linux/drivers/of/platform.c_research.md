# Research: sources/linux/drivers/of/platform.c

## Purpose
`platform.c` translates devicetree nodes into Linux devices, primarily `platform_device` instances and optionally AMBA devices. It provides population, depopulation, managed population, default early population, and dynamic reconfiguration handling.

## Important APIs/data structures
Exported APIs include `of_find_device_by_node()`, `of_device_register()`, `of_device_unregister()`, `of_device_alloc()`, `of_platform_device_create()`, `of_platform_bus_probe()`, `of_platform_populate()`, `of_platform_default_populate()`, `of_platform_device_destroy()`, `of_platform_depopulate()`, `devm_of_platform_populate()`, and `devm_of_platform_depopulate()`.

Important tables include `of_skipped_node_table`, which skips nodes such as `operating-points-v2`, the default bus match table for `simple-bus`, `simple-mfd`, `isa`, and optionally `arm,amba-bus`, and `reserved_mem_matches`, which enumerates selected `/reserved-memory` compatibles that should become platform devices.

## Control flow
Device creation starts with `of_device_alloc()`, which allocates a platform device, converts address resources with `of_address_to_resource()`, attaches the OF fwnode, assigns a parent, and generates a bus id. `of_platform_device_create_pdata()` checks availability and `OF_POPULATED`, allocates the device, sets DMA masks, bus type, platform data, MSI configuration, and registers the device.

Recursive population is driven by `of_platform_bus_create()`. It optionally requires a `compatible` property, skips excluded nodes, honors `OF_POPULATED_BUS`, applies auxdata name/platform data overrides, creates AMBA devices for `arm,primecell`, creates a platform device otherwise, and recurses into children only when the node matches the bus match table.

`of_platform_populate()` walks children of the root with strict compatible checking and pauses/resumes supplier sync state while doing so. `of_platform_bus_probe()` is the older bus-probing variant. `of_platform_default_populate_init()` handles default boot-time population for PPC displays, selected reserved-memory devices, `/firmware`, simple framebuffers, and then the rest of the default tree.

Depopulation uses `of_platform_device_destroy()` and `of_platform_depopulate()` to recursively unregister devices marked as OF-populated. The devm wrappers register depopulation as a device-managed resource. Under `CONFIG_OF_DYNAMIC`, `of_platform_notify()` reacts to OF add/remove events to create or destroy devices as overlays or other dynamic changes modify the tree.

## Dependencies
The file depends on OF address translation, IRQ/MSI setup, DMA masks, the platform bus, optional AMBA support, sysfb handling, device links, and dynamic OF reconfiguration notifiers. Most of the implementation is inside `CONFIG_OF_ADDRESS`, so address translation support is a central build-time dependency.

## Integration points
Overlay application and removal in `overlay.c` become device creation/destruction through the dynamic reconfiguration notifier. Property/fwnode code in `property.c` supplies fwnode handles and device-link metadata used by the driver core. Platform drivers bind to devices produced here via normal platform-bus matching.

## Risks
The `OF_POPULATED` and `OF_POPULATED_BUS` flags are the main duplicate-prevention mechanism; incorrect flag handling can create duplicate devices or skip valid nodes. `of_platform_device_create_pdata()` returns `NULL` for several distinct failure modes, so callers often lose precise error reasons. Dynamic removal must avoid touching manually created devices and must recurse only through OF-populated buses. Default population has platform-specific branches that can mask errors for non-boot displays or nonessential devices.

## Test/build signals
`unittest.c` exercises `of_platform_populate()` and `of_platform_depopulate()` by creating devices under `/testcase-data/platform-tests` and verifying they are later destroyed. Overlay tests indirectly validate the dynamic notifier path. Build signals are controlled by `CONFIG_OF_ADDRESS`, `CONFIG_ARM_AMBA`, `CONFIG_OF_DYNAMIC`, PPC-specific display handling, and default initcall ordering via `arch_initcall_sync()` and `late_initcall_sync()`.
