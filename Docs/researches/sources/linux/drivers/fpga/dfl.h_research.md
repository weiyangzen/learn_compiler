# Research: sources/linux/drivers/fpga/dfl.h

## Purpose
This header is the internal contract for the DFL subsystem. It defines DFL register offsets, bitfields, feature identifiers, feature-device metadata, port operation hooks, enumeration structures, container-device state, and internal helper prototypes shared by DFL core and DFL feature drivers.

## Important APIs/Data Structures
Important register definitions include `DFH`, `GUID_L/H`, `NEXT_AFU`, DFHv1 parameter/CSR fields, FME capability/port-offset registers, and Port control/status registers. Core structures include `struct dfl_feature`, `struct dfl_feature_dev_data`, `struct dfl_feature_platform_data`, `struct dfl_fpga_enum_info`, `struct dfl_fpga_enum_dfl`, and `struct dfl_fpga_cdev`. `struct dfl_fpga_port_ops` allows hidden/released port operations to remain reachable.

## Control Flow
The header itself does not execute code, but it defines the data flow used by `dfl.c`: parent drivers populate `dfl_fpga_enum_info`, DFL core builds `dfl_feature_dev_data`, platform drivers initialize each `dfl_feature`, and port/SR-IOV operations use container lookup helpers. Inline helpers gate feature-device exclusive/shared use, locate features by id, identify FME/Port DFH headers, and get feature MMIO bases.

## Dependencies
It includes kernel bitfield, char-device, eventfd, interrupt, platform-device, UUID, and FPGA region headers. The definitions are tightly coupled to Intel DFL hardware layout and public DFL device types from `linux/dfl.h`.

## Integration Points
`dfl-pci.c` uses the enumeration and DFH helper declarations. `dfl.c` implements almost all prototypes. DFL feature drivers use `to_dfl_feature_dev_data()`, feature lookup helpers, and ioctl/IRQ helpers to integrate with the common platform-device model.

## Risks
The header centralizes register-layout assumptions; changing masks or identifiers can break all DFL enumeration and feature drivers. Inline feature lookup warns and returns NULL for missing MMIO, so callers must not blindly dereference. Open/exclusive counters are simple helpers and depend on callers holding the feature-data mutex.

## Test/Build Signals
Build signals are broad: all DFL users must compile against these definitions. Runtime validation comes indirectly through correct FME/Port identification, feature resource mapping, DFL private driver binding, and SR-IOV port operations.
