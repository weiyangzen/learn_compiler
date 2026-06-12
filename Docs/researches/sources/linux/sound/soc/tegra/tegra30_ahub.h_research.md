# Research: sources/linux/sound/soc/tegra/tegra30_ahub.h

## Purpose
This header defines Tegra30/Tegra124 AHUB CIF bitfields, APBIF and AHUB register maps, TX/RX CIF enums, exported AHUB APIs, CIF configuration structures, SoC data, and the AHUB private state.

## Important APIs/Data Structures
The first section defines AUDIOCIF packing fields for Tegra30 and Tegra124 variants, including threshold, audio/client channels, audio/client bits, expand, stereo conversion, replicate, direction, truncate, and mono conversion.

The register definitions cover APBIF channel control/clear/status/FIFO/CIF registers, link/misc/live-status/interrupt registers, and AHUB audio RX route registers. `enum tegra30_ahub_txcif` and `enum tegra30_ahub_rxcif` define XBAR source/sink IDs.

The exported API prototypes cover APBIF RX/TX FIFO allocation, enable/disable/free, RX source selection, and CIF packing. `struct tegra30_ahub_cif_conf` is the common CIF description passed to Tegra30/Tegra124 packing functions. `struct tegra30_ahub` stores clocks, resets, base address, regmaps, and FIFO usage bitmaps.

## Control Flow
The header has no executable flow. It defines the enum arithmetic and register stride/count macros used by `tegra30_ahub.c` to allocate APBIF FIFO channels, derive DMA names, compute FIFO MMIO addresses, and program route registers.

## Dependencies
The declarations require kernel DMA address types, regmap, reset, clock, device, and bitmap support from the including C file's headers. It is consumed by the AHUB implementation and by other Tegra audio drivers that call exported AHUB APIs.

## Integration Points
This header is the public contract for Tegra30-era AHUB users. External audio modules allocate FIFO endpoints, configure CIF format through the AHUB driver, and set XBAR routing with the enums defined here.

## Risks
The snapshot contains an apparent enum typo, `TEGRA30_AHUB_RXcIF_APBIF_RX2`, with a lowercase `c`, which would break callers expecting the consistent `RXCIF` spelling. `TEGRA124_AUDIOCIF_CTRL_CLIENT_CHANNELS_MASK` uses Tegra30 shift/mask symbols rather than the Tegra124 symbols, suggesting a field-definition bug. The private state fixes `resets[21]`, so it must stay aligned with reset data in the C file.

## Test/Build Signals
Build coverage should include both the AHUB C file and users that reference RXCIF enum names. Tests should validate CIF packing for Tegra30 and Tegra124 layouts, FIFO enum arithmetic for all APBIF channels, and register stride/count macros used by regmap access callbacks.
