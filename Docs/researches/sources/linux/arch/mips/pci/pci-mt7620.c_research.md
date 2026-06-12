# Research: sources/linux/arch/mips/pci/pci-mt7620.c

## Purpose
This file implements PCIe host support for MediaTek/Ralink MT7620/MT7628-class MIPS SoCs. It configures the PCIe PHY, resets and powers the controller, provides config-space access callbacks, registers the controller, and maps the downstream device interrupt.

## Important APIs/data structures
- `pci_config_read()` / `pci_config_write()`: host config-space accessors installed in `mt7620_pci_ops`.
- `mt7620_pci_hw_init()` and `mt7628_pci_hw_init()`: SoC-specific PHY/power bring-up helpers.
- `mt7620_pci_probe()`: platform-driver probe handling reset, link training, BAR setup, ranges, and controller registration.
- `pcibios_map_irq()`: assigns the root complex or downstream endpoint interrupt and performs late device command/BAR programming.
- `struct pci_controller mt7620_controller`.

## Control flow
At `arch_initcall` time the platform driver is registered. `mt7620_pci_probe()` obtains the PCIe reset controller, maps bridge and PCIe register blocks, broadens global resource trees, asserts/deasserts reset, enables the PCIe clock, asserts `PERST_N`, runs the SoC-specific hardware init path based on `ralink_soc`, waits for link, deasserts reset, and checks link-up status. If no card is detected it powers the block back down and aborts. Otherwise it programs host MEM/IO base registers, BAR/class values, enables interrupts, applies extra config writes described as SDK “voodoo,” loads OF ranges into `mt7620_controller`, and registers the host bridge. Later, `pcibios_map_irq()` handles root-complex BAR setup or assigns `RALINK_INT_PCIE0` for the endpoint and ensures common command/cacheline/latency settings.

## Dependencies
- Device tree resources and reset controls.
- Ralink system-controller registers and SoC ID globals from `asm/mach-ralink/*`.
- Generic MIPS PCI helpers `pci_load_of_ranges()` and `register_pci_controller()`.
- Linux platform-driver, delay, IRQ, and OF PCI infrastructure.

## Integration points
- Integrates with the common PCI layer through `mt7620_controller`.
- Consumes the global `ralink_soc` classification set by Ralink SoC identification code.
- Uses DT compatibility `"mediatek,mt7620-pci"` and OF range parsing for resource windows.

## Risks
- Several failure paths return `-1` instead of standard errno values, reducing error specificity.
- The configuration sequence contains opaque magic values and “voodoo” comments, so maintenance requires hardware-specific knowledge.
- `pcibios_map_irq()` performs nontrivial device configuration side effects, meaning IRQ mapping order influences BAR and command register state.
- No-card detection powers the block down; transient link timing problems could make enumeration depend on fixed delays.

## Test/build signals
- Runtime logs include explicit messages for unsupported hardware, PLL lock failure, missing card detection, and chosen IRQ mappings.
- Successful link training should lead to a registered PCIe root bus and a discovered endpoint on bus 1/slot 0.
- Build requires MT7620 PCI support and the supporting Ralink SoC code paths.
