# Research: sources/linux/drivers/platform/surface/surface_aggregator_registry.c

## Purpose

This file is the static SSAM client-device registry for Surface devices whose SSAM functions cannot be auto-detected. It declares software nodes for batteries, hubs, HID functions, thermal/performance devices, fans, tablet switches, and detachment devices, groups them by Surface model, and instantiates matching clients through the SSAM platform hub driver.

## Important APIs/Data Structures

- `struct software_node` definitions encode SSAM device names using the `ssam:dd:cc:tt:ii:ff` module-alias format.
- Node groups such as `ssam_node_group_sp8`, `ssam_node_group_sp9`, `ssam_node_group_sb3`, `ssam_node_group_sl5`, and others list the devices expected on each product family.
- `ssam_node_tmp_perf_profile_with_fan` carries a `has_fan` property for platform profile drivers that also control fan behavior.
- `ssam_platform_hub_acpi_match` maps Microsoft ACPI HIDs to node groups.
- `ssam_platform_hub_of_match` maps ARM/QCOM compatible strings to node groups.
- `ssam_platform_hub_probe()` registers the selected software-node group and instantiates SSAM clients.

## Control Flow

- Probe first chooses a node group from ACPI match data, falling back to OF machine match data.
- It binds to the SSAM controller to enforce provider lifetime and suspend/resume ordering.
- It registers the software-node group, obtains the root fwnode, assigns it as the platform device's secondary fwnode, and calls `__ssam_register_clients()` to instantiate child SSAM devices.
- Remove tears down instantiated clients, clears the secondary fwnode, and unregisters the software-node group.

## Dependencies

- Uses Linux ACPI, OF, platform device, software node/property, and module infrastructure.
- Depends on SSAM device registration helpers from `<linux/surface_aggregator/device.h>`.
- Depends on stable SSAM alias naming and per-device target category/target/instance/function encodings.

## Integration Points

- The SSAM controller is the provider for all instantiated client devices.
- Hub nodes can become parents for hot-pluggable child devices managed by `surface_aggregator_hub.c`.
- Client drivers bind to the registered SSAM devices via their own SSAM device IDs.
- ACPI and OF matching determine which static device inventory is exposed on a given Surface model.

## Risks

- The registry is hand-maintained; missing or incorrect nodes prevent client drivers from binding or can instantiate unsupported devices.
- Product groups share nodes where hardware is similar; subtle model differences can require separate node groups or properties.
- Software-node registration is global for the group and must be unregistered on every probe failure path after registration.
- The same SSAM alias under different parent nodes represents different physical topology; parent assignment must be correct for hot-removal behavior.

## Test/Build Signals

- Build signal: platform driver compiles with ACPI/OF/software-node support and SSAM device helpers.
- Runtime signal: matching ACPI HID or OF compatible should create the expected SSAM child devices under `surface_aggregator_platform_hub`.
- Model coverage checks should verify each listed Surface product exposes batteries, HID functions, hubs, fans, sensors, and tablet switch devices appropriate for that model.
- Removal should unregister all clients and software nodes without leaked fwnode references.
