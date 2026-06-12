# Research: sources/linux/arch/powerpc/platforms/44x/hsta_msi.c

## Purpose
Adds MSI support for PPC4xx SoCs that generate MSI interrupts through High Speed Transfer Assist hardware. It wires a DT-described HSTA block into PCI host bridge MSI setup callbacks.

## Important APIs/Data Structures
- `struct ppc4xx_hsta_msi`: global MSI state, including remapped MMIO address, bitmap allocator, IRQ map, and supported IRQ count.
- `hsta_setup_msi_irqs()` / `hsta_teardown_msi_irqs()`: controller ops installed into each PCI hose.
- `hsta_find_hwirq_offset()`: reverse map from Linux IRQ to HSTA offset.

## Control Flow
- `hsta_msi_probe()` maps the HSTA MMIO resource, counts IRQs from the DT node, allocates an MSI bitmap and offset-to-hwirq table, maps each IRQ, then installs MSI setup/teardown callbacks into all existing PCI host bridges.
- MSI allocation assigns one bitmap slot per descriptor, uses a 128-bit aligned address stride (`irq * 0x10`), and programs an MSI message whose data payload is ignored by HSTA.
- Teardown clears the MSI descriptor association and frees the bitmap slot.

## Dependencies
- OF platform devices, `msi_bitmap`, PCI core MSI descriptor APIs, `hose_list`, and platform IRQ mapping.

## Integration Points
- Extends already-created PCI host bridges by replacing their controller MSI hooks.
- Intended for 44x boards that select `PPC4xx_HSTA_MSI`.

## Risks
- The implementation uses a single global HSTA instance and assumes one compatible block.
- If callback installation races with host-bridge creation order, some hoses could miss MSI enablement.
- Unsupported MSI-X requests fail immediately.

## Test/Build Signals
- Build signal is presence under `CONFIG_PPC4xx_HSTA_MSI`.
- Runtime signals include successful probe of `"ibm,hsta-msi"` and working MSI delivery for PCI devices using standard MSI, not MSI-X.
