# Research: sources/linux/drivers/pci/pcie/portdrv.c

## Purpose

`portdrv.c` implements the PCI Express Port Bus driver. It binds to PCIe Root Ports, Upstream/Downstream Ports, and Root Complex Event Collectors, discovers supported port services, allocates child `pcie_device` service devices, assigns IRQ vectors, registers the `pci_express` service bus, and initializes service drivers.

## Important APIs/Data Structures

`struct portdrv_service_data` is used for service lookup. The important external APIs are `pcie_port_find_device()`, `pcie_port_service_register()`, and `pcie_port_service_unregister()`. Global policy flags are `pcie_ports_disabled`, `pcie_ports_native`, and `pcie_ports_dpc_native`, parsed from `pcie_ports=`.

The file defines `pcie_port_bus_type`, the `pcieport` PCI driver, PCI error handlers for the port driver, and DMI handling to disable MSI for PME on specific systems.

## Control Flow

Initialization exits if port services are disabled, registers service drivers through `pcie_init_services()`, applies DMI quirks, and registers the `pcieport` PCI driver. Probe validates the PCIe port type, links RCEC associations for RCECs, discovers capabilities, enables the PCI device, initializes service IRQs, creates one child service device per enabled service bit, saves PCI state, and configures runtime PM for bridge D3-capable ports.

Capability discovery checks native ownership and hardware support for hotplug, AER, PME, DPC, and bandwidth notification. IRQ setup first tries MSI-X/MSI with message numbers from PCIe/AER/DPC registers, then falls back to INTx. PME, hotplug, and bandwidth notification share the PCIe capability interrupt message number.

The service bus matches child devices by service bit and optional port type, invokes each service driver's probe/remove callbacks, and fans out suspend/resume/runtime callbacks to children by offset lookup.

## Dependencies

The file depends on PCI core driver registration, PCIe capability access, IRQ vector allocation, PM/runtime PM, DMI, AER availability, PME MSI policy, DPC capability discovery, and service initialization functions declared in `portdrv.h`.

## Integration Points

All listed service drivers register through this file's service bus. `aer_inject.c` uses `pcie_port_find_device()` to find the AER service. `portdrv.h` defines the service device and driver structures consumed here. AER/DPC/PME/bandwidth control availability is determined here before individual service probes run.

## Risks

IRQ vector allocation is subtle because message numbers may require more vectors than services. Falling back to INTx can affect sharing and PME quirks. Native ownership checks prevent conflicts with firmware; forcing native or DPC-native bypasses that. Service device cleanup must free IRQ vectors only after child services are unregistered. Runtime PM must not suspend ports that are not bridge-D3 safe.

## Test/Build Signals

Build signal is `CONFIG_PCIEPORTBUS`. Runtime signals include `pci_express` bus devices under PCIe ports, successful service probe logs, correct IRQ vector assignment for AER/DPC/PME/bwctrl, `pcie_ports=compat/native/dpc-native` behavior, DMI PME MSI disabling, runtime PM autosuspend only on bridge-D3-capable ports, and port error recovery callbacks restoring port state.
