# Research: sources/linux/include/linux/ssb/ssb_driver_pci.h

## Purpose
This header defines the SSB PCI core register map and helper APIs for PCI/PCIe host bridge behavior, interrupt routing, broadcast registers, GPIO, SPROM shadowing, and platform PCI BIOS integration.

## Important APIs/Data Structures
Important constants cover PCI core control, arbiter, interrupt, mailbox, GPIO, backplane-to-PCI translation, config windows, SPROM shadow area, and board flags. The main structure is `ssb_pcicore`. APIs include `ssb_pcicore_init()`, `ssb_pcicore_dev_irqvecs_enable()`, `ssb_pcicore_plat_dev_init()`, and `ssb_pcicore_pcibios_map_irq()`, with stubs when disabled.

## Control Flow
PCI core initialization prepares the core for host/device use. IRQ-vector enabling and platform hooks are available only under the relevant PCI host/embedded configuration. Disabled configurations return default errors or no-op behavior.

## Dependencies
It depends on PCI structures, SSB devices, SSB core revision data, and PCI host configuration options.

## Integration Points
This file integrates SSB with Linux PCI host support, PCI BIOS platform setup, IRQ mapping, SPROM shadow access, and SSB-to-PCI address translation.

## Risks
Risks include wrong backplane-to-PCI translation bits, invalid interrupt routing, misuse of revision-specific registers, and silently receiving stub behavior in non-PCI builds.

## Test/Build Signals
Signals include `CONFIG_SSB_DRIVER_PCICORE` and PCI host builds, PCI enumeration, IRQ vector enablement, platform IRQ mapping, SPROM shadow access, and suspend/resume over PCI.
