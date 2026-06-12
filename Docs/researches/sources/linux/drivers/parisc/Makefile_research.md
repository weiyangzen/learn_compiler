# Research: sources/linux/drivers/parisc/Makefile

## Purpose
`Makefile` maps PA-RISC Kconfig symbols to driver objects and encodes build ordering constraints for PCI and non-PCI PA-RISC platform devices.

## Important APIs and Data Structures
- The file defines no C APIs; its important data is the `obj-*` object list.
- Object mappings include `iosapic.o`, `sba_iommu.o`, `lba_pci.o`, `ccio-dma.o`, `gsc.o`, `lasi.o`, `asp.o`, `wax.o`, EISA objects, `hppb.o`, `dino.o`, `superio.o`, `led.o`, `pdc_stable.o`, and always-built `power.o`.
- The comments document ordering constraints: CCIO before potential subdevices, GSC before LASI/WAX, ASP/WAX before EISA adapters for IRQ regions, and EISA before PCI for IRQ region ownership.

## Control Flow
- Kbuild appends objects according to `CONFIG_*` values.
- The listed order determines link/init ordering for built-in objects, which matters because many PA-RISC platform drivers register with `arch_initcall()` and depend on earlier bus/resource setup.

## Dependencies
- Driven by symbols from `sources/linux/drivers/parisc/Kconfig`.
- Depends on surrounding kernel Kbuild mechanics for `obj-y`, `obj-$(CONFIG_*)`, and module/built-in expansion.

## Integration Points
- `CONFIG_IOMMU_CCIO` links `ccio-dma.o`, used by Dino for IOMMU pointer lookup and resource allocation.
- `CONFIG_GSC_LASI` links both `lasi.o` and `asp.o`, so ASP initialization is coupled to LASI support.
- `CONFIG_GSC_DINO` links `dino.o`, the GSC-to-PCI bridge driver.
- `obj-y += power.o` ensures PA-RISC power handling is always compiled for this directory.

## Risks
- Reordering lines can change init-time resource and IRQ ownership, especially around CCIO, GSC, ASP/WAX, EISA, and PCI.
- Removing `asp.o` from the LASI line would break ASP support despite no separate Kconfig symbol.
- Adding new PA-RISC bus drivers without respecting the documented ordering can introduce boot-time probe failures.

## Test and Build Signals
- Build validation should inspect `make V=1` or generated built-in object order for key configs.
- Configuration combinations to test include `CONFIG_IOMMU_CCIO`, `CONFIG_GSC_LASI`, `CONFIG_GSC_WAX`, `CONFIG_EISA`, `CONFIG_HPPB`, and `CONFIG_GSC_DINO`.
- Runtime signal is successful early PA-RISC bus enumeration with IRQ regions claimed before dependent PCI/EISA devices probe.
