# Research: sources/linux/drivers/thermal/pcie_cooling.c

## Purpose
`pcie_cooling.c` registers PCIe ports as thermal cooling devices by throttling the downstream link target speed. Higher cooling states correspond to lower PCIe link speeds.

## Important APIs and Data Structures
The public APIs are `pcie_cooling_device_register(struct pci_dev *port)` and `pcie_cooling_device_unregister(struct thermal_cooling_device *cdev)`. Cooling operations implement max/current/set state using the port's subordinate bus speed fields and `pcie_set_target_speed()`.

## Control Flow
Registration builds a cooling device name from the PCI device name and calls `thermal_cooling_device_register()`. `get_max_state` computes how many speed steps exist from 2.5 GT/s to the subordinate bus maximum. `get_cur_state` derives the cooling state from current bus speed. `set_cur_state` converts the requested cooling state back to a target PCIe speed and asks PCI bandwidth control to apply it.

## Dependencies
The file depends on PCI core types, `linux/pci-bwctrl.h`, thermal cooling device APIs, allocation helpers, and compile-time assumptions about contiguous `enum pci_bus_speed` values.

## Integration Points
PCIe port drivers or PCI thermal policy code can register a cooling device for a port and bind it into thermal zones. The actual speed change is delegated to the PCI bandwidth control helper.

## Risks
The arithmetic assumes PCIe speed enum values are contiguous; static assertions catch known enum drift at build time. The code assumes `port->subordinate` is valid and has populated current/max bus speeds. Thermal state validation is left to the thermal core and `pcie_set_target_speed()`. Reducing link speed can affect device throughput and latency.

## Test and Build Signals
Build coverage needs PCI, PCI bandwidth control, and thermal cooling support. Runtime success is a cooling device named with `PCIe_Port_Link_Speed_` plus a PCI name and successful state changes reflected in link speed. Failure signals include `-ENOMEM` during name allocation and errors returned by `pcie_set_target_speed()`.
