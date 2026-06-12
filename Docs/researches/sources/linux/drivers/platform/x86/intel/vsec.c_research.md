# Research: sources/linux/drivers/platform/x86/intel/vsec.c

## Purpose
This PCI driver discovers Intel VSEC/DVSEC extended capabilities and creates auxiliary devices for feature drivers such as PMT telemetry, watcher, crashlog, SDSI, TPMI, and discovery. It is the resource-enumeration bridge from PCI config-space capabilities to auxiliary-bus consumers.

## Important APIs/data structures
`struct vsec_priv` tracks platform info, dependency state, suppliers, platform mapping, and found capability bits. `intel_vsec_add_aux()` is exported for adding a prepared `intel_vsec_device` to the auxiliary bus. `intel_vsec_register()` lets non-PCI paths register static headers. `intel_vsec_set_mapping()` and `intel_vsec_get_mapping()` store/retrieve OOBMSM package mapping data.

## Control flow
Probe enables the PCI device, loads `intel_vsec_platform_info` from the PCI ID table, initializes dependency state, then repeatedly walks DVSEC, VSEC, and optional static headers until supported capabilities are found or dependencies settle. Each header is validated, converted to memory resources, checked for conflicts, wrapped in `intel_vsec_device`, and added as an auxiliary device. PCI error recovery removes affected aux devices, restores PCI state, and re-probes.

## Dependencies
The file depends on PCI extended capability helpers, the auxiliary bus, IDA/XArray allocation, device links, resource reservation, and `linux/intel_vsec.h`. Build-time feature availability is checked with `IS_ENABLED()` for downstream feature drivers.

## Integration points
Auxiliary device names come from VSEC IDs: `telemetry`, `watcher`, `crashlog`, `sdsi`, `tpmi`, and `discovery`. OOBMSM variants encode dependencies so telemetry can wait for discovery/TPMI suppliers. The PCI ID table maps Intel platform device IDs to platform capability masks and quirks.

## Risks
Capability dependency resolution can skip features if supplier drivers are disabled or headers are missing. Resource arithmetic depends on firmware-provided entry counts, sizes, offsets, BAR indices, and quirks such as table offset shifting. Error recovery re-runs probe after removing aux devices and must keep XArray/IDA state consistent.

## Test/build signals
Build requires `CONFIG_AUXILIARY_BUS`-style support and downstream feature configs for useful devices. Runtime signals are auxiliary devices named with the `intel_vsec` module prefix, debug/info logs for unsupported revisions, and `-ENODEV` probe results when no supported capabilities are found.
