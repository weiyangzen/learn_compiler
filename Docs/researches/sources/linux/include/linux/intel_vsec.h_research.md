# Research: sources/linux/include/linux/intel_vsec.h

## Purpose
Defines Intel Vendor Specific Extended Capability discovery data structures and auxiliary-device registration helpers.

## Important APIs/Data Structures
Capability macros, DVSEC table macros, discovery-source and VSEC ID enums, `struct intel_vsec_header`, quirk flags, PMT callbacks, feature dependencies, platform info, VSEC device, OOBMSM mapping, telemetry regions, PMT feature groups, and registration/mapping/group helpers are declared.

Structures: `struct device`, `struct pci_dev`, `struct resource`, `struct intel_vsec_header`, `struct pmt_callbacks`, `struct vsec_feature_dependency`, `struct intel_vsec_platform_info`, `struct intel_vsec_device`, `struct oobmsm_plat_info`, `struct telemetry_region`, `struct pmt_feature_group`.
Enums: `enum intel_vsec_disc_source`, `enum intel_vsec_id`, `enum intel_vsec_quirks`.
Representative macros/constants: `VSEC_CAP_UNUSED`, `VSEC_CAP_TELEMETRY`, `VSEC_CAP_WATCHER`, `VSEC_CAP_CRASHLOG`, `VSEC_CAP_SDSI`, `VSEC_CAP_TPMI`, `VSEC_CAP_DISCOVERY`, `VSEC_FEATURE_COUNT`, `INTEL_DVSEC_ENTRIES`, `INTEL_DVSEC_SIZE`, `INTEL_DVSEC_TABLE`, `INTEL_DVSEC_TABLE_BAR`, `INTEL_DVSEC_TABLE_OFFSET`, `TABLE_OFFSET_SHIFT`.
Representative prototypes/inlines: `int (*read_telem)(struct device *dev, u32 guid, u64 *data, loff_t off, u32 count);`; `u32 (*acpi_disc)[4];`; `return container_of(dev, struct intel_vsec_device, auxdev.dev);`; `return container_of(auxdev, struct intel_vsec_device, auxdev);`; `return ERR_PTR(-ENODEV);`; `intel_pmt_get_regions_by_feature(enum pmt_feature_id id);`; `void intel_pmt_put_feature_group(struct pmt_feature_group *feature_group);`.

## Control Flow
A PCI parent discovers VSEC/DVSEC tables, builds platform info and resources, registers auxiliary devices, and PMT/VSEC clients obtain feature groups or mappings.

## Dependencies
- Direct includes: `linux/auxiliary_bus.h`, `linux/bits.h`, `linux/err.h`, `linux/intel_pmt_features.h`.
- Configuration gates observed: `CONFIG_INTEL_PMT_TELEMETRY`, `CONFIG_INTEL_VSEC`.

## Integration Points
Connects PCI extended capabilities, auxiliary bus, Intel PMT/TPMI/crashlog/SDSI features, debugfs/resource mapping, and optional `CONFIG_INTEL_VSEC` stubs.

## Risks
Table BAR/offset decoding and quirk flags are hardware-specific. Disabled configs return `-ENODEV`/NULL stubs, so client code must handle missing registration support.

## Test/Build Signals
This report was produced from header-level inspection only. Build signals to watch are compile coverage for all including drivers, configuration combinations that select the conditional stubs, section/lifetime warnings for init-only annotations where present, and ABI-facing changes to exported names, struct layouts, sysfs attributes, netlink fields, or input/IIO event codes.
