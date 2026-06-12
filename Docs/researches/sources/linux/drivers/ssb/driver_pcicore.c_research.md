# Research: sources/linux/drivers/ssb/driver_pcicore.c

## Purpose
This file implements support for the SSB PCI/PCIe core in both client mode and optional embedded host mode. It configures PCI interrupt routing, host bridge windows, PCIe workarounds, and MDIO/SerDes settings.

## Important APIs/Data Structures
Key APIs include `ssb_pcicore_init()`, `ssb_pcicore_dev_irqvecs_enable()`, and, under host mode, `ssb_pcicore_plat_dev_init()` and `ssb_pcicore_pcibios_map_irq()`. Internal state uses `struct ssb_pcicore`, global `extpci_core`, config-space spinlocks, `struct pci_ops`, resources, and a `struct pci_controller`.

## Control Flow
Initialization enables the PCI core if needed, detects host mode on eligible embedded chips, and either initializes host mode or client mode. Host mode resets the external PCI bus, programs SSB-to-PCI I/O/config/memory windows, enables bridge resources and interrupts, maps I/O space, and registers a PCI controller. Client mode fixes SPROM core index, disables PCI interrupts, and applies PCIe SerDes workarounds. `ssb_pcicore_dev_irqvecs_enable()` routes an SSB device interrupt through PCI config masks or SSB interrupt vectors and then runs PCI or PCIe setup workarounds once.

## Dependencies
The file depends on SSB core register accessors, Linux PCI APIs, MIPS bus probing for host mode, delay helpers, embedded SSB PCI hooks, and SSB PCI/PCIe register definitions.

## Integration Points
`main.c` initializes the PCI core when queued buses are attached. `embedded.c` delegates PCI platform-device setup and IRQ mapping to this file. PCI-host wrapper code uses PCI SSB buses, while SSB client drivers call `ssb_pcicore_dev_irqvecs_enable()` to make their interrupts visible.

## Risks
Host mode is MIPS-specific and assumes only one external PCI core through a global pointer. Config-space access catches bus exceptions but still relies on correct window programming and delays after reset. PCIe workarounds are revision-specific and incomplete in places marked TODO. Interrupt routing differs between PCI core revisions and PCIe, making regressions easy on older chips.

## Test/Build Signals
Build with `CONFIG_SSB_DRIVER_PCICORE`; host mode requires `CONFIG_SSB_PCICORE_HOSTMODE`. Runtime checks include client-mode PCI and PCIe initialization, SPROM core index fixup, interrupt vector enablement, host-mode external PCI enumeration, bridge fixups, IRQ mapping, SerDes/MDIO transactions, and suspend/resume resetting `setup_done`.
