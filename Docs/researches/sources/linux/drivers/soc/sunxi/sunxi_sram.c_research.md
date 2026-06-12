# Research: sources/linux/drivers/soc/sunxi/sunxi_sram.c

## Purpose
This file implements the Allwinner sunXi SRAM controller driver. It manages ownership switching for SRAM sections, exposes a debugfs view of current SRAM mappings, and registers a restricted syscon regmap for selected controller registers.

## Important APIs/data structures
`struct sunxi_sram_func`, `sunxi_sram_data`, and `sunxi_sram_desc` describe SRAM section mux values and claimed state. Static descriptors cover A10 SRAM A3/A4, C1, D, and A64 SRAM C mappings. Exported APIs are `sunxi_sram_claim()` and `sunxi_sram_release()`. `struct sunxi_sramc_variant` describes per-SoC register availability for EMAC clocks, LDO control, and THS offset.

## Control flow
`sunxi_sram_probe()` stores the device, reads variant data, maps controller registers, optionally creates and registers a regmap, populates child devices, and creates debugfs `sram`. A client calls `sunxi_sram_claim()`, which parses its `allwinner,sram` phandle, validates the requested function, takes `sram_lock`, rejects already claimed sections, writes the mux bits, and marks the section claimed. `sunxi_sram_release()` clears only the claimed flag.

## Dependencies
The driver depends on OF phandles, MMIO access, spinlocks, debugfs, syscon/regmap, platform device population, and `linux/soc/sunxi/sunxi_sram.h`.

## Integration points
Client device drivers request SRAM ownership through the exported claim/release APIs. Child `mmio-sram` nodes and compatible section nodes describe the SRAM layout in devicetree.

## Risks
Release does not restore a default mux value, so ownership discipline is external. The global `base` and descriptor claimed flags assume a single controller instance. Incorrect DT phandle arguments can select the wrong function or fail probe/defer.

## Test/build signals
Build with `CONFIG_SUNXI_SRAM` and `REGMAP_MMIO`. Runtime checks include successful controller probe, debugfs contents matching hardware mux state, clients receiving `-EBUSY` for double claims, and working EMAC/LDO/THS syscon access only on variants that expose those registers.
