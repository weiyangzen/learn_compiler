# Research: sources/linux/drivers/dma/dw/Kconfig

## Purpose
- Defines the configuration options for Synopsys DesignWare AHB DMA support, its PCI binding, and the related Renesas RZ/N1 DMAMUX.
- Separates the reusable DW DMAC core from platform and PCI transport wrappers at configuration time.

## Important APIs/Data Structures
- `config DW_DMAC_CORE` is an internal tristate that selects `DMA_ENGINE`.
- `config DW_DMAC` enables the platform driver for memory-mapped DesignWare AHB DMA controllers.
- `config DW_DMAC_PCI` enables the PCI transport binding.
- `config RZN1_DMAMUX` exposes an additional DMAMUX driver layered in front of DW DMAC on supported Renesas systems.

## Control Flow
- Kconfig selection determines whether core objects, platform wrappers, PCI wrappers, and optional DMAMUX support are compiled.
- The platform and PCI options both select `DW_DMAC_CORE`, ensuring the shared implementation is present when a transport binding is enabled.
- No runtime logic is present here.

## Dependencies
- `DW_DMAC` depends on `HAS_IOMEM`; `DW_DMAC_PCI` depends on `PCI` and `HAS_IOMEM`; `RZN1_DMAMUX` depends on `DW_DMAC` plus architecture or compile-test conditions.
- The choices here are realized by the matching Makefile object graph.

## Integration Points
- Controls whether `core.c`, `dw.c`, `idma32.c`, `platform.c`, `pci.c`, `of.c`, and `acpi.c` participate in the build.
- Encodes the expected transport split for the DesignWare DMA family.

## Risks
- Symbol dependency mistakes can yield configurations that compile transport glue without the right core or helper pieces.
- The internal `DW_DMAC_CORE` symbol is easy to overlook during refactors because it is not user-facing but still critical to object composition.

## Test/Build Signals
- Build coverage under `DW_DMAC`, `DW_DMAC_PCI`, and mixed OF/ACPI settings is the main signal.
- Kconfig visibility and dependency enforcement are the first-line checks for configuration correctness.
