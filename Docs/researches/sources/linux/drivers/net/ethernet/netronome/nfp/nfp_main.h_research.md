# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nfp_main.h

## Purpose
This header defines PF-wide state and cross-module PF APIs for the NFP driver.

## Important APIs and Data Structures
- `struct nfp_pf` is the central PF container: PCI/CPP/app handles, mapped BAR areas, mailbox symbol, IRQ table, SR-IOV counts, firmware/runtime metadata, NSP ETH/sensor info, hwmon/debugfs handles, vNIC/port lists, workqueue, and shared-buffer state.
- `struct nfp_dumpspec` stores firmware dump TLVs.
- Prototypes cover PF net probe/remove, hwmon, MAC assignment, runtime-symbol mapping, mailbox commands, flash update, dumps, shared buffers, devlink params, and link-rate conversions.
- `nfp_netvf_pci_driver` and `nfp_devlink_ops` are external integration declarations.

## Control Flow
The header itself has no runtime flow. It defines ownership and locking expectations; notably many mutable PF fields are protected by the devlink instance lock after probe.

## Dependencies
It depends on Linux ethtool, list, PCI, workqueue, and devlink headers plus forward declarations for NFP core and port/net objects.

## Integration Points
`nfp_main.c` owns PF allocation and lifecycle. `nfp_devlink.c`, `nfp_hwmon.c`, app code, net code, shared-buffer code, and flash/dump code use the declarations and `struct nfp_pf` fields.

## Risks
`struct nfp_pf` aggregates hardware mappings and lifecycle-sensitive pointers; stale or partially initialized fields can cause crashes during error paths. Locking comments are important because app/devlink/SR-IOV code can mutate PF state after probe.

## Test and Build Signals
Compile coverage across PF, devlink, hwmon, app, shared-buffer, and net modules validates declarations. Runtime signals are correct probe/remove behavior, devlink lock assertions in app helpers, and absence of use-after-free during error unwind.
