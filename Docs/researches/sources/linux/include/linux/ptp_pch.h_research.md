# Research: sources/linux/include/linux/ptp_pch.h

## Purpose
Declares helper accessors for PCH PTP hardware registers and station address setup.

## Important APIs/Data Structures
APIs include `pch_ch_control_write()`, channel event read/write, source UUID low/high reads, RX/TX snapshot reads, and `pch_set_station_address()`. The main referenced object is `struct pci_dev`.

## Control Flow
PTP PCH users call these wrappers with a PCI device to access control, event, UUID, timestamp snapshot, and station address functionality.

## Dependencies
Includes `linux/types.h` and references PCI devices.

## Integration Points
PCH Ethernet/PTP driver code uses these helpers to coordinate timestamping register access.

## Risks
Register access ordering and device lifetime are implementation concerns. The header assumes callers pass the correct PCI device and valid station address buffer.

## Test/Build Signals
PCH driver builds and hardware or emulated register tests for timestamp snapshots and station address programming are relevant.
