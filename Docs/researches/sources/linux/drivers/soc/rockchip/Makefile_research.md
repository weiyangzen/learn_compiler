# Research: sources/linux/drivers/soc/rockchip/Makefile

## Purpose
Maps Rockchip SoC Kconfig symbols to build objects.

## Important APIs/Data Structures
- `obj-$(CONFIG_ROCKCHIP_GRF) += grf.o`
- `obj-$(CONFIG_ROCKCHIP_IODOMAIN) += io-domain.o`
- `obj-$(CONFIG_ROCKCHIP_DTPM) += dtpm.o`

## Control Flow
No runtime flow exists. Kbuild expands selected config symbols into object compilation and linkage.

## Dependencies
Depends on the Rockchip Kconfig symbols and Kbuild infrastructure.

## Integration Points
This is the build integration layer for the three Rockchip SoC support drivers in this subset.

## Risks
Missing or incorrect object mappings make Kconfig selections ineffective. There are no composite objects here, so dependency grouping must be handled in source/Kconfig.

## Test/Build Signals
Build with each `CONFIG_ROCKCHIP_*` enabled and verify the corresponding object is compiled.
