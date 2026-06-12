# Research: sources/linux/drivers/pci/hotplug/cpcihp_zt5550.c

## Purpose

This file implements the Intel/Ziatech ZT5550 CompactPCI host-controller adapter for the generic CompactPCI hotplug core. It discovers the ZT5550 PCI controller, maps its control registers, registers a `struct cpci_hp_controller`, registers the CompactPCI bus segment, and either uses ENUM# interrupts or polling to notify the cPCI core about hot-swap events.

## Important APIs/Data Structures

- `zt5550_hc_driver` is the PCI driver bound to `PCI_VENDOR_ID_ZIATECH` / `PCI_DEVICE_ID_ZIATECH_5550_HC`.
- `zt5550_hpc` and `zt5550_hpc_ops` are the generic CompactPCI hotplug controller objects passed to `cpci_hp_register_controller()`.
- `zt5550_hc_config()` enables the PCI function, reserves BAR1 MMIO space, maps it, derives register pointers, and masks direct and indexed interrupts.
- `zt5550_hc_query_enum()` reads `ENUM_PORT` and tests `ENUM_MASK` to expose ENUM# state to the cPCI core.
- `zt5550_hc_enable_irq()`, `zt5550_hc_disable_irq()`, and `zt5550_hc_check_irq()` implement optional interrupt support for the generic cPCI controller.
- Module parameters `debug` and `poll` select diagnostic logging and polling mode.

## Control Flow

Module initialization requests I/O port `ENUM_PORT`, then registers `zt5550_hc_driver`. Probe runs `zt5550_hc_config()`, fills `zt5550_hpc_ops`, and registers the controller. If `poll` is false it wires the controller IRQ, shared IRQ flags, and interrupt callbacks; otherwise the generic core only queries ENUM# through polling.

After registering the controller, probe locates the DEC 21154 bridge that represents the primary CompactPCI bus, stores its subordinate bus as `bus0`, registers cPCI slots `0x0a` through `0x0f`, and starts the cPCI hotplug system. Remove performs the reverse order: stop hotplug, unregister the bus and controller, then unmap and release the ZT5550 controller resources.

## Dependencies

- Generic CompactPCI hotplug interfaces from `cpci_hotplug.h`.
- Register and bit definitions from `cpcihp_zt5550.h`.
- PCI driver, BAR resource, MMIO, and port I/O APIs.
- A DEC 21154 bridge device on the target platform; the driver assumes one cPCI bridge and one host controller.

## Integration Points

- Integrates upward with the cPCI hotplug core through `cpci_hp_register_controller()`, `cpci_hp_register_bus()`, `cpci_hp_start()`, and matching unregister/stop calls.
- Integrates downward with ZT5550 hardware through BAR1 direct registers, indexed host-controller registers, and the fixed ENUM# digital I/O port.
- Exposes runtime policy via the `poll` module parameter, allowing operation without host-controller IRQ callbacks.

## Risks

- The driver uses global singleton state and explicitly treats a second controller as an error; multi-controller boards are unsupported.
- Bridge discovery is hard-coded to the first DEC 21154 found, so unrelated matching bridges or absent subordinate buses can break setup.
- `zt5550_hc_cleanup()` does not clear `hc_dev` after disabling the device, so paths assuming NULL means unconfigured must stay within the module lifecycle.
- Interrupt checking only tests whether `CSR_INTSTAT` is nonzero; it does not decode or clear individual interrupt causes here.
- The fixed `ENUM_PORT` dependency is platform-specific and must be reserved successfully before the PCI driver can load.

## Test/Build Signals

- Build signal: `CONFIG_HOTPLUG_PCI_CPCI_ZT5550`-style builds must compile this PCI driver with `cpci_hotplug.h` and `cpcihp_zt5550.h`.
- Probe signal: logs should show the ZT5550 driver version, successful MMIO reservation/remap, controller registration, cPCI bus registration, and cPCI start.
- Polling signal: loading with `poll=1` should log use of ENUM# polling mode and avoid IRQ callbacks.
- Runtime signal: ENUM# assertion should cause the generic cPCI core to observe `zt5550_hc_query_enum()` state or a valid shared IRQ through `zt5550_hc_check_irq()`.
