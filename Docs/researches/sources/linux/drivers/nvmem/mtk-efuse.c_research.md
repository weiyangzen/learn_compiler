# Research: sources/linux/drivers/nvmem/mtk-efuse.c

## Purpose
Registers a byte-addressable MediaTek eFuse NVMEM provider and optionally fixes GPU speedbin cells into supported-hardware bitmasks.

## Important APIs/data structures
`struct mtk_efuse_pdata` selects post-processing. `mtk_reg_read()` byte-reads MMIO. `mtk_efuse_fixup_dt_cell_info()` attaches `mtk_efuse_gpu_speedbin_pp()` to matching small cells.

## Control flow
Probe maps the eFuse resource, reads match data, fills an NVMEM config with legacy fixed cells, optional cell fixup, and resource size, registers it, then creates a companion `mtk-socinfo` platform device. Remove unregisters that companion device.

## Dependencies
Uses platform resource mapping, device property match data, NVMEM provider core, and platform device registration.

## Integration points
Supports `mediatek,mt8173-efuse`, `mediatek,mt8186-efuse`, and generic `mediatek,efuse`. The socinfo child depends on this provider for SoC identification.

## Risks
Static post-processing only handles cells named with `gpu-speedbin` prefix and up to 3 bits. Failure to register `mtk-socinfo` is non-fatal, leaving SoC information unavailable. Init uses `subsys_initcall`, which affects ordering.

## Test/build signals
Build and load messages include `Failed to register efuse driver` and an informational missing SoC info message if child registration fails.
