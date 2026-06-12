# Research: sources/linux/drivers/cxl/port.c

## Purpose

This file is the CXL port driver. It manages switch and endpoint ports on the CXL bus, reads CDAT locality data, enumerates endpoint decoders, adds downstream ports, enables optional RAS handling, and triggers opportunistic region assembly from enabled endpoint decoders.

## Important APIs/Data Structures

- `cxl_port_probe()` dispatches between switch-port and endpoint-port setup.
- `cxl_switch_port_probe()`, `cxl_endpoint_port_probe()`, `cxl_ras_unmask()`, and `discover_region()` are the main probe helpers.
- `cxl_port_add_dport()` is the `add_dport` callback that allocates a downstream-port object and updates decoder targets.
- `devm_cxl_add_endpoint()` is the exported helper used by `mem.c` to create the endpoint port for a memdev.
- CDAT sysfs exposure is implemented by `CDAT_read()` and the `cxl_cdat_attribute_group`.

## Control Flow

- On bind, the driver checks whether a port is an endpoint or switch and runs the appropriate probe path.
- Switch-port probe resets `nr_dports` and caches CDAT early. Endpoint-port probe caches and parses CDAT, schedules memdev detach cleanup, sets up endpoint decoders, optionally enables RCH-specific RAS, unmasks RAS interrupt bits when PCIe AER is native, and finally walks child decoders to call `cxl_add_to_region()` on committed AUTO decoders.
- When an upstream agent discovers a new downstream port, `cxl_port_add_dport()` ensures component registers and switch decoders exist, creates the `cxl_dport`, parses switch CDAT, and refreshes decoder target lists.
- `devm_cxl_add_endpoint()` records the ancestry chain in `struct cxl_ep`, creates the terminal endpoint port, and arranges automatic teardown.

## Dependencies

- Device core, AER, and devm cleanup.
- Shared memdev and PCI helpers from `cxlmem.h` and `cxlpci.h`.
- CXL core routines for decoder setup, CDAT parsing, region assembly, and RAS setup.

## Integration Points

- Consumes memdevs created by `pci.c` and attached by `mem.c`.
- Works with platform-created roots and ports from `cxl_acpi` and the CXL core.
- Exposes CDAT data to userspace and provides the topology layer required by PMEM and DAX region drivers.

## Risks

- Topology lifetime is multi-level: parent ports, downstream ports, endpoints, and memdev detach work must remain synchronized or stale ancestry chains can persist.
- RAS unmasking intentionally depends on native AER ownership; changing the policy can conflict with firmware-managed error handling.
- Region discovery is opportunistic and ignores per-endpoint failures, so debugging missing regions requires looking beyond a simple probe return code.

## Test/Build Signals

- Build signal: the module registers via `subsys_initcall(cxl_port_init)` and depends on correct CXL bus ids and attribute groups.
- Runtime signal: visible CXL ports with optional `CDAT` binary attributes, successful dport creation, and automatic region assembly from committed decoders confirm the driver is functioning.

