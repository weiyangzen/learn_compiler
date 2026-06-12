# Research: sources/linux/drivers/pci/controller/pcie-brcmstb.c

## Purpose
This file implements the Broadcom STB PCIe root-complex driver for several Broadcom and Raspberry Pi related SoCs. It brings up the controller, configures inbound and outbound address windows, manages PERST and bridge resets, optionally enables the controller's internal MSI block, and participates in system suspend/resume. It also contains SoC-specific register offset tables and quirks for BCM2711, BCM2712, BCM4908, BCM7216, BCM7278, BCM7425, BCM7435, BCM7712, and generic STB variants.

## Important APIs/Data Structures
`struct brcm_pcie` is the main controller state: MMIO base, clock, reset controls, selected SoC config, MSI state, memory controller sizes, downstream regulator state, bridge reset state, and panic/die notifiers. `struct pcie_cfg_data` carries per-compatible behavior such as register offsets, SoC family, PERST callback, bridge software-init callback, optional post-setup hook, inbound window count, PHY presence, and error-report support. `struct brcm_msi` owns the internal MSI parent domain, IRQ bitmap, chained interrupt, target address, and legacy/non-legacy interrupt register layout. `struct inbound_win` records PCIe inbound BAR window size, CPU address, and PCI offset.

Key APIs exported to the PCI core are `brcm_pcie_ops` and `brcm7425_pcie_ops`, which provide `.map_bus`, `.add_bus`, and `.remove_bus`; `brcm_pcie_probe()` allocates the host bridge and `pci_host_probe()` scans it. MSI setup uses `msi_create_parent_irq_domain()`, `irq_set_chained_handler_and_data()`, and `generic_handle_domain_irq()`.

## Control Flow
Probe allocates a `pci_host_bridge`, selects `pcie_cfg_data` from the OF match table, maps controller registers, reads link-speed and `brcm,enable-ssc`, obtains clocks and resets, enables the clock, runs reset/RESCAL/PHY startup, and calls `brcm_pcie_setup()`. Setup resets the bridge, configures SerDes state, miscellaneous controller mode bits, inbound windows from `dma-ranges`, root-complex mode, SCB memory controller sizes, MSI target address, ASPM and link-width behavior, root port class code, outbound memory windows from host bridge resources, endian mode, and any SoC post-setup hook.

After setup, probe reads hardware revision, rejects unsupported BCM4908 PERST revisions, optionally enables internal MSI when `msi-parent` points back to the PCIe node, assigns host bridge ops/sysdata, and calls `pci_host_probe()`. The `.add_bus` callback enables downstream regulators for the first child bus and starts the link; `.remove_bus` disables them. Removal stops/removes the root bus, unregisters error notifiers when present, removes MSI, powers down the link/PHY, rearms RESCAL, and disables the clock. Suspend turns off the link, stops PHY, rearms RESCAL, conditionally disables downstream regulators if no device may wake, then disables the clock. Resume reverses that sequence and restores MSI registers.

## Dependencies
The driver depends on OF PCI host bridge parsing, platform resources, clocks, reset controls, optional regulator supplies, PCI core host bridge APIs, generic config access helpers, irqdomain/MSI library support, chained IRQ handling, and optional panic/die notifier infrastructure. It includes `../pci.h` for shared PCI constants such as reset timing.

## Integration Points
Device tree compatible strings map to `brcm_pcie_match` entries. DT properties used by the file include `dma-ranges`, `brcm,scb-sizes`, `aspm-no-l0s`, `num-lanes`, `brcm,clkreq-mode`, `brcm,enable-ssc`, `max-link-speed`, and `msi-parent`. The driver exposes internal MSI as a PCI MSI parent domain when selected by DT. It integrates downstream regulator control through child bus OF nodes and PCI bus add/remove hooks. Error reporting for capable SoCs registers panic and die notifiers to dump outbound configuration or memory access failures.

## Risks
Address-window programming is sensitive to `dma-ranges` correctness, alignment, power-of-two sizing, and SoC-specific inbound window behavior; bad data can make endpoint DMA target the wrong memory. Config accesses are guarded against link-down aborts, but link state races remain important around suspend/resume and bus scanning. MSI behavior differs sharply before hardware revision 3.3, where only eight legacy MSI bits are available. Regulator lifetime is tied to the first downstream bus and wake-capable devices, so changes in PCI bus ordering or power-management callbacks can affect endpoint power. Some paths intentionally avoid bridge shutdown for BCM2712 because shutting down the bridge can block access to shared RESCAL registers.

## Test/Build Signals
Build coverage requires the platform driver to compile with PCI, OF, MSI, IRQ domain, regulator, reset, and PM dependencies enabled. Runtime signals include probe messages for `clkreq-mode`, link-up speed/width and SSC status, internal MSI probe failures, invalid inbound window errors, and panic/die error dumps on BCM7216-style hardware. Suspend/resume validation should check link recovery, regulator behavior with wake-capable endpoints, restored MSI delivery, and correct operation across legacy and non-legacy MSI revisions.
