# Research: sources/linux/include/xen/platform_pci.h

## Purpose
`platform_pci.h` defines the Xen platform PCI I/O-port protocol constants and helper predicates for deciding whether legacy emulated NICs/disks should be unplugged in PVHVM guests.

## Important APIs/data structures
- I/O-port offsets include `XEN_IOPORT_MAGIC`, `UNPLUG`, `DRVVER`, `SYSLOG`, `PROTOVER`, and `PRODNUM`.
- Product/version constants identify the Linux platform driver.
- Unplug flags include `XEN_UNPLUG_ALL_IDE_DISKS`, `ALL_NICS`, `AUX_IDE_DISKS`, `UNNECESSARY`, and `NEVER`.
- `xen_must_unplug_nics()` and `xen_must_unplug_disks()` are compile-time config predicates.
- `xen_has_pv_devices()` and related helpers are real declarations under `CONFIG_XEN_PVHVM`, otherwise simple stubs.

## Control flow
The platform driver reads magic/protocol values from the PCI I/O-port area, writes product/driver identity, and writes unplug flags to request removal of emulated devices once PV frontends are available. Helper predicates gate this on Xen PVHVM and frontend configuration.

## Dependencies
The header depends on Xen PVHVM configuration, block/net Xen frontend config symbols, and platform PCI driver code that performs actual port I/O.

## Integration points
It integrates early Xen HVM platform probing, PV driver startup, and legacy IDE/NIC unplug behavior. It protects guests from duplicate emulated and PV devices.

## Risks
Incorrect unplug decisions can remove the only boot disk/NIC or leave duplicate devices visible. The helpers are configuration-sensitive, so module/built-in differences matter.

## Test/build signals
Build signals include platform PCI code compiling across PVHVM and non-PVHVM configs. Runtime signals include correct magic value detection, successful unplug requests, and `xen_has_pv_*` reporting matching actual XenStore devices.
