# Research: sources/linux/drivers/pci/pcie/portdrv.h

## Purpose

`portdrv.h` is the private interface between the PCIe port bus driver and port service implementations. It defines service identifiers, service device/driver structures, registration APIs, PME helpers, and optional CXL RCH AER hooks.

## Important APIs/Data Structures

Service bits are `PCIE_PORT_SERVICE_PME`, `PCIE_PORT_SERVICE_AER`, `PCIE_PORT_SERVICE_HP`, `PCIE_PORT_SERVICE_DPC`, and `PCIE_PORT_SERVICE_BWCTRL`, with `PCIE_PORT_DEVICE_MAXSERVICES` set to five. `struct pcie_device` represents one service instance attached to a PCIe port and stores IRQ, parent port, service bit, private data, and embedded `struct device`.

`struct pcie_port_service_driver` describes a service driver with probe/remove, suspend/resume, runtime PM, slot reset, supported port type, service bit, and embedded `struct device_driver`. Helpers `to_pcie_device()`, `to_service_driver()`, `set_service_data()`, and `get_service_data()` support conversions and per-service private data.

Registration APIs are `pcie_port_service_register()` and `pcie_port_service_unregister()`. `pcie_port_find_device()` locates a service device for a PCIe port.

## Control Flow

The header itself has no runtime flow, but it defines how port service flow works. Each service implementation exposes an init function such as `pcie_aer_init()`, `pcie_pme_init()`, or `pcie_dpc_init()`, with inline no-op stubs when disabled. Services register a `pcie_port_service_driver`; the port bus matches it to child `pcie_device` instances by service bit and port type; callbacks then manage hardware resources.

## Dependencies

The header depends on core device-driver types and PCI types. It conditionally depends on `CONFIG_PCIEAER`, `CONFIG_HOTPLUG_PCI_PCIE`, `CONFIG_PCIE_PME`, `CONFIG_PCIE_DPC`, and `CONFIG_CXL_RAS`. Stubs hide disabled services from callers.

## Integration Points

`portdrv.c` consumes the service definitions and registration APIs. `aer.c`, `pme.c`, `dpc.c`, and `bwctrl.c` define service drivers using this structure. `aer_inject.c` uses `pcie_port_find_device()`. `aer_cxl_rch.c` exports CXL RCH hooks declared here, while `aer.c` can call them unconditionally because stubs exist.

## Risks

The service bit layout and `PCIE_PORT_DEVICE_MAXSERVICES` must remain synchronized with the IRQ array indexing in `portdrv.c`. Callback signatures are private contracts; changing them affects all services. Conditional stubs can hide missing feature coverage during build testing, so enabled configurations must also be exercised.

## Test/Build Signals

Build signals include all service combinations compiling with no missing symbols. Runtime signals include service private data being set before IRQ handlers use it, correct service matching by bit and port type, clean service unregister, PME MSI-disable behavior when `CONFIG_PCIE_PME` is enabled, and no calls into CXL RCH code when `CONFIG_CXL_RAS` is disabled.
