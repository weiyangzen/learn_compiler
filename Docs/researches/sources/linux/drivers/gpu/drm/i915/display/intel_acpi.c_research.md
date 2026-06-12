# Research: sources/linux/drivers/gpu/drm/i915/display/intel_acpi.c

## Purpose

`intel_acpi.c` implements i915 display ACPI integration. It probes Intel display `_DSM` methods, evaluates BIOS-data support DSMs, assigns ACPI-style display IDs to DRM connectors, attaches connector firmware nodes, and registers ACPI video/backlight support.

## Important APIs and data structures

- Public functions: `intel_register_dsm_handler()`, `intel_unregister_dsm_handler()`, `intel_dsm_get_bios_data_funcs_supported()`, `intel_acpi_device_id_update()`, `intel_acpi_assign_connector_fwnodes()`, and `intel_acpi_video_register()`.
- DSM GUIDs: `intel_dsm_guid` for platform mux info and `intel_dsm_guid2` for BIOS data function support.
- Local helpers: `intel_dsm_port_name()`, `intel_dsm_mux_type()`, `intel_dsm_platform_mux_info()`, `intel_dsm_pci_probe()`, `intel_dsm_detect()`, and `acpi_display_type()`.
- ACPI display ID bitfields define display index, type, vendor bits, BIOS detection, VGA dependency, pipe ID, and device-ID scheme.

## Control flow

- DSM registration calls `intel_dsm_detect()`, which scans VGA-class PCI devices, probes each ACPI handle for the Intel DSM mux function, dumps mux info if present, and recognizes switchable graphics only when two VGA devices and a DSM handle exist.
- `intel_dsm_get_bios_data_funcs_supported()` evaluates the second DSM GUID function on the display PCI device and frees the returned ACPI object.
- `intel_acpi_device_id_update()` iterates all Intel connectors, maps connector type to ACPI display type, assigns a type-local display index, and stores the resulting ID in `connector->acpi_device_id`.
- `intel_acpi_assign_connector_fwnodes()` walks child firmware nodes in connector order. Integrated panel connector types prefer ACPI child address `0x1f` when available, otherwise the next child fwnode is used.
- `intel_acpi_video_register()` registers ACPI video support and conditionally registers ACPI video backlight if i915 has an internal panel backlight implementation without an actual backlight device.

## Dependencies

The file depends on Linux PCI and ACPI APIs, ACPI video support, DRM logging, and i915 display core/types/utilities. Connector iteration and type mapping depend on DRM connector objects and Intel connector wrappers.

## Integration points

- Display driver initialization can call DSM detection and ACPI video registration.
- Connector setup uses `intel_acpi_device_id_update()` and `intel_acpi_assign_connector_fwnodes()` to provide firmware-facing connector identity.
- Backlight registration coordinates with native i915 panel backlight state to avoid premature ACPI backlight registration.

## Risks

- Firmware node assignment assumes final connector order before it is called; changing connector creation order affects fwnode mapping.
- DSM probing logs malformed firmware packages but otherwise continues, so bad firmware can silently reduce mux information quality.
- Integrated display fwnode special-casing to ACPI address `0x1f` is platform-conventional but not universal.
- `intel_unregister_dsm_handler()` is empty, so any future registration side effects would need matching cleanup.

## Test/build signals

- Build coverage requires `CONFIG_ACPI`; the header provides stubs otherwise.
- Runtime diagnostics include `_DSM` debug logs, mux package validation logs, and ACPI video/backlight registration effects.
- Validation should inspect connector `acpi_device_id`, `fwnode`, and backlight provider behavior on internal panels, external displays, and switchable graphics systems.
