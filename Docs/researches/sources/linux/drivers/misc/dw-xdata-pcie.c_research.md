# Research: sources/linux/drivers/misc/dw-xdata-pcie.c

## Purpose
This file implements a PCI driver and miscdevice interface for the Synopsys DesignWare xData PCIe traffic generator/performance block. It can start continuous read or write traffic and report measured throughput through sysfs attributes.

## Important APIs/data structures
Important structures are `struct dw_xdata_regs`, the MMIO register layout; `struct dw_xdata_region`, a physical/virtual BAR mapping pair; and `struct dw_xdata`, the driver state containing max transfer lengths, mutex, PCI device, and miscdevice.

The sysfs API is two read/write attributes under the miscdevice: `write` and `read`. Writing a boolean starts or stops traffic in that direction; reading reports MB/s-like throughput calculated from hardware counters.

## Control flow
Probe enables the PCI device, maps BAR0, enables bus mastering, allocates state, records max write/read lengths from PCIe MPS and read request size, allocates an ID, names and registers a miscdevice, initializes target address registers, and stores driver data.

`dw_xdata_start()` stops any existing transfer, clears status, sets continuous burst mode and pattern, writes a control word for read or write, waits briefly, and logs if traffic appears started. `dw_xdata_stop()` clears the repeat bit. `dw_xdata_perf()` snapshots counters, enables performance counting for 100 ms, snapshots again, and computes a rate. Remove stops traffic, deregisters the miscdevice, frees its name, and releases the ID.

## Dependencies
The file depends on Linux PCI, miscdevice, sysfs device attributes, bitfield helpers, mutexes, delays, IDA, and Synopsys PCI device ID macros. It uses BAR0 constants from PCI endpoint-function headers.

## Integration points
It registers a `pci_driver` matching `PCI_DEVICE_DATA(SYNOPSYS, EDDA, NULL)`. Userspace interacts through the dynamically named miscdevice `dw-xdata-pcie.<id>` and its sysfs attributes. The hardware block itself consumes the programmed target address in endpoint memory offset `0x8000000`.

## Risks
The traffic generator runs continuously until stopped, which can affect PCIe bandwidth and endpoint behavior. Remove parses the miscdevice name to recover the ID; unexpected name format would skip cleanup. Performance math assumes monotonically increasing counters over the 100 ms interval. Register layout is packed and tightly coupled to hardware.

## Test/build signals
Build signals include `module_pci_driver(dw_xdata_pcie_driver)` and the PCI module device table. Runtime signals include miscdevice registration, sysfs `read`/`write` attributes, debug logs for target address and transfer lengths, and nonzero throughput readings while traffic is active.
