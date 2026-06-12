# Research: sources/linux/drivers/net/ethernet/cadence/Kconfig

## Purpose

This Kconfig file exposes the Cadence Ethernet driver family to kernel configuration. It first defines the vendor menu switch `NET_VENDOR_CADENCE`, then gates the Cadence MACB/GEM core driver (`MACB`), optional IEEE 1588 hardware timestamping (`MACB_USE_HWSTAMP`), and the PCI wrapper (`MACB_PCI`).

## Important APIs/Data Structures

- `config NET_VENDOR_CADENCE` is a boolean vendor grouping option under the Ethernet vendor tree. It depends on `HAS_IOMEM` and defaults to `y` so the specific device prompts remain visible by default.
- `config MACB` is the core `tristate` for Cadence MACB/GEM support. It depends on `HAS_DMA`, `COMMON_CLK`, and `PTP_1588_CLOCK_OPTIONAL`, and selects `PHYLINK` plus `CRC32`.
- `config MACB_USE_HWSTAMP` is a boolean feature flag for IEEE 1588 PTP hardware timestamping. It depends on `MACB` and the non-optional `PTP_1588_CLOCK`.
- `config MACB_PCI` is a wrapper `tristate` that depends on both `MACB` and `PCI`.

## Control Flow

The file is declarative rather than executable. Enabling `NET_VENDOR_CADENCE` reveals the nested Cadence options. Enabling `MACB` causes the core module/object to be built according to the Makefile. Enabling `MACB_USE_HWSTAMP` adds timestamp support code to the `macb` object. Enabling `MACB_PCI` adds a separate PCI driver that instantiates the MACB platform driver through a platform device.

## Dependencies

The top-level vendor prompt requires memory-mapped I/O. The core driver requires DMA and the common clock framework, because `macb_main.c` allocates coherent descriptor rings and manages `pclk`, `hclk`, `tx_clk`, `rx_clk`, and `tsu_clk`. `PHYLINK` is selected because link management is implemented through phylink callbacks. `CRC32` is selected for transmit FCS calculation in the MACB/GEM data path. Hardware timestamping is compiled only when the PTP clock framework is available.

## Integration Points

`MACB` maps to the `macb` module built from `macb_main.o` and optionally `macb_ptp.o`. `MACB_USE_HWSTAMP` controls the `CONFIG_MACB_USE_HWSTAMP` blocks in `macb.h`, `macb_main.c`, and `macb_ptp.c`. `MACB_PCI` maps to the `macb_pci` module, whose PCI probe creates a platform device named `macb` so the core platform driver can bind.

## Risks

The timestamping option is a hard boolean tied to `PTP_1588_CLOCK`, so systems that enable `MACB` without the PTP framework get only the inline no-op timestamp helpers from `macb.h`. `MACB_PCI` depends on the platform driver already being enabled; disabling `MACB` silently removes the PCI wrapper option. Because `NET_VENDOR_CADENCE` defaults to `y`, defconfig churn may expose options even for systems without Cadence hardware.

## Test/Build Signals

Build coverage should include `MACB=m` and `MACB=y`, with and without `MACB_USE_HWSTAMP=y`, to confirm `macb_ptp.o` is included only when expected. PCI coverage requires `MACB_PCI=m` or `y` with `PCI=y`. Configuration failures will appear as unmet dependency prompts, while compile/link failures would usually surface as missing phylink, clock, DMA, CRC32, or PTP symbols.
