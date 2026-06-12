# Research: sources/linux/drivers/net/ethernet/altera/Kconfig

## Purpose
This Kconfig file declares the `ALTERA_TSE` option for the Altera Triple-Speed Ethernet MAC driver.

## Important APIs and Data Structures
`ALTERA_TSE` is a tristate option. It depends on `HAS_DMA` and `HAS_IOMEM`, and selects `PHYLIB`, `PHYLINK`, `PCS_LYNX`, `MDIO_REGMAP`, and `REGMAP_MMIO`.

## Control Flow
When enabled built-in or as a module, Kbuild compiles the composite `altera_tse` driver defined in the sibling Makefile. The help text states the module name is `alteratse`.

## Dependencies
DMA and MMIO support are mandatory. PHY and PCS selections match the main TSE driver's phylink/PCS integration, while the DMA helper files in this work item depend on DMA-capable buffer and descriptor memory.

## Integration Points
The symbol controls compilation of `altera_msgdma.o` and `altera_sgdma.o` as part of `altera_tse-objs`.

## Risks
The Kconfig option covers both SGDMA and MSGDMA support through one driver symbol, so build coverage for both DMA engines is coupled. Runtime hardware selection occurs in the main driver outside this subset.

## Test and Build Signals
Expected build signals include `alteratse` module creation for modular builds and selected phylink/PCS/regmap dependencies. Compile testing should cover both DMA implementation files included in the composite object.
