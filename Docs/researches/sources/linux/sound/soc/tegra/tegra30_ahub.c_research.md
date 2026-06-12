# Research: sources/linux/sound/soc/tegra/tegra30_ahub.c

## Purpose
This file implements the Tegra30/Tegra114/Tegra124 AHUB core driver. It manages APBIF FIFO allocation, FIFO enable/disable, XBAR routing, CIF register packing, clocks/resets, regmaps, runtime PM, and child device population.

## Important APIs/Data Structures
The driver exports FIFO and route helpers: `tegra30_ahub_allocate_rx_fifo()`, `enable_rx_fifo()`, `disable_rx_fifo()`, `free_rx_fifo()`, corresponding TX FIFO functions, `tegra30_ahub_set_rx_cif_source()`, and `tegra30_ahub_unset_rx_cif_source()`.

It also exports `tegra30_ahub_set_cif()` and `tegra124_ahub_set_cif()`, which pack `struct tegra30_ahub_cif_conf` into CIF control registers using Tegra30 or Tegra124 field layouts. A single static global `ahub` holds the active device state.

The platform match table selects SoC data for Tegra30, Tegra114, and Tegra124, mainly reset count and CIF packing function.

## Control Flow
Probe allocates the global AHUB state, copies reset names, records SoC data, gets APBIF and d_audio clocks, gets reset controls, maps APBIF and AHUB MMIO resources, creates two flat-cache regmaps, enables runtime PM, and populates child devices from DT.

Runtime resume asserts resets, enables clocks, waits briefly, deasserts resets, leaves cache-only mode, marks both regmaps dirty, and syncs APBIF and AHUB caches. Runtime suspend returns both regmaps to cache-only mode and disables clocks.

FIFO allocation finds a free APBIF channel bitmap bit, assigns the matching RX/TX CIF enum, returns DMA channel name and FIFO address, programs channel threshold/packing, and programs the CIF format. Route setup writes a single TX source bit into the selected AHUB RX register.

## Dependencies
The file depends on Linux clocks, resets, platform/OF population, regmap, runtime PM, bit operations, and ALSA SoC headers. Register definitions, enums, CIF config, SoC data, and AHUB state come from `tegra30_ahub.h`.

## Integration Points
Other Tegra audio drivers use the exported FIFO allocation and routing functions to attach DMA/I2S/SPDIF endpoints to the AHUB XBAR. The driver populates child devices below the AHUB DT node after the core regmaps and runtime PM are ready.

## Risks
The implementation uses a single global `ahub`, so multiple AHUB instances are not supported and exported APIs have no device argument. FIFO free/enable/disable functions derive channels from enum arithmetic without range checks. The reset name table in this snapshot contains duplicate `"afc2"` and appears to have more entries than `struct tegra30_ahub.resets[21]`, which would trip the `BUILD_BUG_ON`. Any route write replaces the whole RX source register with one bit, so multi-source routing is not represented.

## Test/Build Signals
Static build should catch reset-array size mismatches in this snapshot. Runtime tests should allocate/free all four RX and TX FIFOs, verify `-EBUSY` on exhaustion, check DMA channel names and FIFO addresses, exercise route set/unset for valid CIF pairs, and validate runtime suspend/resume cache synchronization across APBIF and AHUB regmaps.
