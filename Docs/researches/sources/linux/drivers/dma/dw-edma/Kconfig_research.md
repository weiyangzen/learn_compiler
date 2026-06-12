# Research: sources/linux/drivers/dma/dw-edma/Kconfig

## Purpose
- Defines the configuration menu entries for the Synopsys DesignWare eDMA core and its PCIe glue driver.
- Captures the build-time feature split between the reusable core controller support and the specific PCIe transport binding.

## Important APIs/Data Structures
- `config DW_EDMA` enables the common eDMA controller driver with DMA Engine and virtual channel support.
- `config DW_EDMA_PCIE` enables the PCIe glue layer that instantiates the core driver on endpoint-style PCIe devices.
- The file uses Kconfig dependency relationships rather than runtime data structures.

## Control Flow
- At configuration time, enabling `DW_EDMA` selects `DMA_ENGINE` and `DMA_VIRTUAL_CHANNELS`.
- If `DW_EDMA` is enabled, `DW_EDMA_PCIE` becomes visible and can add the PCIe front-end object to the build.
- No runtime logic lives here; this file gates which eDMA source files are compiled and linked.

## Dependencies
- Requires `PCI && PCI_MSI` for the main eDMA symbol and again for the PCIe glue symbol.
- Relies on the matching Makefile to convert these symbols into object lists.

## Integration Points
- Controls whether `dw-edma-core.c`, the v0/HDMA backends, debugfs helpers, and `dw-edma-pcie.c` participate in the kernel build.
- The selected subsystems align with the implementation’s dependency on MSI interrupts and `virt-dma`.

## Risks
- Dependency drift between this Kconfig and the real runtime assumptions would produce configurations that compile poorly or fail at probe time.
- Because the PCIe driver is separate, incomplete symbol selection can build the core without any active transport binding.

## Test/Build Signals
- `menuconfig` visibility and successful compilation under `CONFIG_DW_EDMA=y/m` and `CONFIG_DW_EDMA_PCIE=y/m` are the primary signals.
- Link errors around missing `virt-dma` or DMA Engine symbols would indicate configuration contract breakage.
