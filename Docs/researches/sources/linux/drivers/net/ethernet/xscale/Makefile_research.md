# Research: sources/linux/drivers/net/ethernet/xscale/Makefile

## Purpose
This Makefile builds the Intel XScale IXP Ethernet driver and conditionally builds the IXP46x PTP clock support before the Ethernet object.

## Important APIs and Data Structures
- Under `ifdef CONFIG_PTP_1588_CLOCK_IXP46X`, `obj-$(CONFIG_IXP4XX_ETH) += ptp_ixp46x.o` links the PTP clock support whenever the Ethernet driver is built and PTP support is configured.
- `obj-$(CONFIG_IXP4XX_ETH) += ixp4xx_eth.o` builds the Ethernet driver itself.

## Control Flow
Kbuild evaluates the PTP conditional first. If PTP support is enabled, `ptp_ixp46x.o` is placed before `ixp4xx_eth.o`; the comment says this link order avoids deferred probing. Then the Ethernet object is included according to `CONFIG_IXP4XX_ETH`.

## Dependencies
This file relies on the sibling Kconfig symbols and source files. It also encodes an ordering dependency between the PTP clock provider and the Ethernet consumer that calls `ixp46x_ptp_find()`.

## Integration Points
The build order supports `ixp4xx_eth.c` timestamping integration with `ptp_ixp46x.c`. The object names match the module and platform driver names in the source files.

## Risks
Changing object order can make Ethernet probe run before the PTP provider, causing deferred or missing PHC discovery. Because the PTP object is conditional on both PTP and Ethernet symbols, disabled PTP builds rely on the inline stub in `ixp46x_ts.h`.

## Test and Build Signals
With `CONFIG_IXP4XX_ETH=m` and PTP enabled, the build should include both `ptp_ixp46x.o` and `ixp4xx_eth.o` in the module linkage order. With PTP disabled, only `ixp4xx_eth.o` should be built. The key build signal is absence of unresolved `ixp46x_ptp_find()` references.
