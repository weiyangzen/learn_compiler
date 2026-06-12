# Research: sources/linux/arch/loongarch/pci/pci.c

## Purpose
This file provides core LoongArch PCI glue outside ACPI root enumeration: raw config access wrappers, default MCFG address derivation, cacheline-size initialization, MSI-domain assignment, ACPI IRQ allocation, and device-specific fixups for Loongson display/GPU hardware.

## Important APIs/data structures
- `raw_pci_read()` / `raw_pci_write()`.
- `mcfg_addr_init(int node)`.
- `pcibios_init()` subsystem initcall.
- `pcibios_device_add()` and `pcibios_alloc_irq()`.
- Fixups: `pci_fixup_vgadev()`, `loongson_gpu_fixup_dma_hang()`, and the early/final wrapper fixups.
- Device IDs for Loongson host/display/GPU variants.

## Control flow
- `raw_pci_read/write()` find the target `pci_bus` by domain and bus number and then delegate through the bus ops.
- `mcfg_addr_init()` builds a node-encoded default MCFG base.
- `pcibios_init()` computes the last-level cache line size and publishes `pci_dfl_cache_line_size`.
- `pcibios_device_add()` finds the MSI irq domain corresponding to the PCI domain’s PCH handle and binds it to the device.
- `pcibios_alloc_irq()` defers to ACPI IRQ enabling only when ACPI is active and MSI is not already enabled.
- Final PCI fixups for Loongson display controllers scan for a non-Loongson VGA device and make it the default VGA device.
- GPU DMA-hang fixups map BAR0 registers, toggle per-CRTC output-enable bits off during early fixup and back on during final fixup, waiting for register state to settle.

## Dependencies
- Generic PCI, ACPI, MSI, and VGA arbitration infrastructure.
- LoongArch cacheline-size query `cpu_last_level_cache_line_size()`.
- Loongson platform handles such as `get_pch_msi_handle()`.

## Integration points
- Used during PCI subsystem initialization and per-device bring-up.
- Device fixups run automatically through the PCI fixup mechanism for matching vendor/device IDs.
- Supports both config-space access and interrupt-domain wiring for the architecture.

## Risks
- Hardware fixups perform direct BAR mapping and register toggling based on device IDs and offsets; mistakes can hang display hardware or touch the wrong registers.
- `raw_pci_read/write()` silently return `-EINVAL` if the bus is not found, so upstream callers need to handle missing domains correctly.
- Default MCFG address encoding assumes node bits at a fixed location.

## Test/build signals
- Build signal: `subsys_initcall(pcibios_init)`.
- Runtime signals: proper MSI domain assignment, ACPI IRQ allocation, default VGA selection, and informational logs from DMA-hang fixups.
