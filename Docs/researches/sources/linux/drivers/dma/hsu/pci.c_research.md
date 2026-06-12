# Research: sources/linux/drivers/dma/hsu/pci.c

## Purpose
This file is the PCI transport wrapper for the HSU DMA core. It discovers Intel HSU DMA PCI devices, maps BAR0, allocates a single IRQ vector, forwards interrupts into the reusable HSU DMA core helpers, and applies a platform-specific shared-IRQ quirk.

## Important APIs/data structures
- `hsu_pci_probe()`: PCI probe routine.
- `hsu_pci_irq()`: interrupt handler that iterates active channels from `DMAISR`.
- `hsu_pci_dma_remove()`: devm cleanup hook that calls `hsu_dma_remove()`.
- PCI ids `PCI_DEVICE_ID_INTEL_MFLD_HSU_DMA` and `PCI_DEVICE_ID_INTEL_MRFLD_HSU_DMA`.
- Exported core APIs consumed from [hsu.c](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/hsu/hsu.c): `hsu_dma_probe`, `hsu_dma_remove`, `hsu_dma_get_status`, `hsu_dma_do_irq`.

## Control flow
- `hsu_pci_probe()` enables the PCI device, maps BAR0 with `pcim_iomap_regions()`, sets bus mastering/MWI, enforces a 32-bit DMA mask, allocates one IRQ vector, fills `struct hsu_dma_chip`, calls `hsu_dma_probe()` to register the DMAEngine core, installs a devm cleanup action, then requests the IRQ.
- `hsu_pci_irq()` reads `HSU_PCI_DMAISR`, iterates set bits up to `chip->hsu->nr_channels`, calls `hsu_dma_get_status()` for each, treats pure timeout status as handled, and passes real completion/error status to `hsu_dma_do_irq()`.
- For the MRFLD device id, probe disables the IRQ immediately because the line is shared with UART IP and expected to be handled from the UART side only.
- Module registration is handled by `module_pci_driver(hsu_pci_driver)`.

## Dependencies
- PCI core, IRQ core, and the internal HSU header [hsu.h](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/hsu/hsu.h).
- Reusable HSU DMA core implementation in [hsu.c](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/hsu/hsu.c).

## Integration points
- Bridges PCI discovery to the transport-neutral HSU DMA core.
- Shares one IRQ across all HSU DMA channels and uses the core’s per-channel status/IRQ handlers to keep errata handling centralized.
- Connected to build/config by [Kconfig](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/hsu/Kconfig) and [Makefile](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/hsu/Makefile).

## Risks
- The MRFLD quirk disables the IRQ entirely in this driver; correct behavior depends on the UART side servicing the shared line.
- The wrapper assumes one BAR and one IRQ vector are sufficient for all supported hardware.
- Probe uses a hard 32-bit DMA mask, so systems expecting wider addressing through this device are unsupported.

## Test/build signals
- Successful probe requires PCI enablement, BAR0 mapping, IRQ vector allocation, core `hsu_dma_probe()` success, and IRQ request success.
- `MODULE_DEVICE_TABLE(pci, hsu_pci_id_table)` and `module_pci_driver()` provide the build/module discovery signals.
