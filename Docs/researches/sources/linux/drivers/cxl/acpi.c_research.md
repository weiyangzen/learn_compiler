# Research: sources/linux/drivers/cxl/acpi.c

## Purpose
Implements ACPI-based CXL root discovery and resource publication. It parses CEDT tables, creates CXL root decoders and host-bridge ports, reflects CXL windows into the global resource tree, and exposes platform QoS and XOR-address translation hooks.

## Important APIs/data structures
- `cxl_do_xormap_calc()`: exported helper implementing self-inverting XOR interleave translation.
- `cxl_acpi_cfmws_verify()` / `__cxl_parse_cfmws()`: validate and instantiate root decoders from CFMWS entries.
- `cxl_parse_cxims()`: parse XOR map structures for XOR-interleaved windows.
- Host-bridge helpers `add_host_bridge_dport()` and `add_host_bridge_uport()`.
- `cxl_acpi_probe()`: root orchestration entry point.

## Control flow
At init, the platform driver registers via `subsys_initcall_sync()`. Probe creates a CXL root, installs QoS and PRM address-translation hooks, discovers host bridges through ACPI/PCI traversal, parses each CFMWS window into a `cxl_root_decoder`, mirrors those resources into `iomem_resource`, pairs published resources back to decoders, then scans host bridges again to register upstream ports and optional NVDIMM bridges. ACPI `_DSM` support supplies QTG/QoS class lookup, while XOR mapping and CXIMS parsing attach translation callbacks to root decoders when firmware describes XOR interleave arithmetic.

## Dependencies
- ACPI CEDT parsing, ACPI `_DSM`, HMAT, and PRMT-related platform data.
- CXL core types and helper APIs from `cxl.h`, `cxlpci.h`, and the core subsystem.
- PCI root-bridge discovery and Linux resource-tree management.

## Integration points
- Exports `cxl_do_xormap_calc` for the `cxl_translate` namespace.
- Invokes `cxl_setup_prm_address_translation()` from `core/atl.c`.
- Creates the root-level topology consumed later by region, memdev, and bandwidth code.

## Risks
- Individual CFMWS decode failures are logged but intentionally do not fail overall ACPI driver load, so partial platform enumeration is possible.
- Resource expansion/truncation against `iomem_resource` is complex and topology-sensitive.
- Mixed virtual-host and restricted-host hierarchies are explicitly treated as unsupported.
- Correctness depends heavily on firmware table quality; malformed lengths, invalid interleave arithmetic, or missing CXIMS entries disable features.

## Test/build signals
- Build signal is `CONFIG_CXL_ACPI` plus successful linkage into `cxl_acpi.o`.
- Runtime signal is early subsystem initialization, root decoder creation, and successful `cxl_bus_rescan()` after ACPI enumeration.
- The file contains no selftests; firmware table parsing success is the main integration signal.
