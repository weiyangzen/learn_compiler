# Research: sources/linux/drivers/net/ethernet/broadcom/bgmac.h

## Purpose
This header defines Broadcom GMAC register constants, descriptor formats, feature flags, private state, exported common-driver APIs, and inline bus-indirection helpers used by the BGMAC common driver and its BCMA/platform front-ends.

## Important APIs/Data Structures
- Register constants cover device control/status, interrupts, PHY access, DMA rings, MIB counters, UniMAC offsets, BCMA-specific control bits, and descriptor fields.
- Feature flags such as `BGMAC_FEAT_CLKCTLST`, `BGMAC_FEAT_NO_RESET`, `BGMAC_FEAT_FORCE_SPEED_2500`, and `BGMAC_FEAT_IDM_MASK` drive common reset/init behavior.
- `struct bgmac_slot_info`, `struct bgmac_dma_desc`, `struct bgmac_dma_ring`, and `struct bgmac_rx_header` define DMA buffer ownership and descriptors.
- `struct bgmac` contains platform or BCMA bus-specific state, common netdevice/NAPI/DMA/stat state, PHY state, and callback function pointers.
- Prototypes expose common lifecycle, PHY, PM, and BCMA MDIO helpers.
- Inline wrappers such as `bgmac_read()`, `bgmac_write()`, `bgmac_idm_read()`, `bgmac_clk_enable()`, and `bgmac_phy_connect()` dispatch through front-end callbacks.

## Control Flow
The header itself does not run code beyond inline helpers. It defines the abstraction that lets `bgmac.c` operate without knowing whether registers are accessed through BCMA or platform MMIO. Front-end drivers fill the callback pointers in `struct bgmac`; common code then uses the inline wrappers during probe, reset, DMA setup, interrupt handling, and link management.

## Dependencies
- Depends on Linux network, DMA, NAPI, phylib, BCMA, and UniMAC definitions through includers.
- Shared by `bgmac.c`, `bgmac-bcma.c`, `bgmac-bcma-mdio.c`, and `bgmac-platform.c`.

## Integration Points
- Forms the internal ABI between common BGMAC logic and bus-specific wrappers.
- Register and descriptor definitions are the contract between driver code and GMAC/UniMAC/DMA hardware.
- Exported prototypes coordinate module boundaries when BGMAC common code and front-end code are built separately.

## Risks
- Incorrect feature flags or callback wiring can lead the common driver to access unsupported registers or miss required reset/clock steps.
- Descriptor and ring sizing constants constrain DMA memory layout; changing them must match hardware limits.
- Register constants are shared across BCMA and platform variants with some front-end-specific behavior, so assumptions in one variant can affect another.

## Test/Build Signals
- Compile-time validation comes from successful builds of all BGMAC front-end files against this header.
- Runtime validation is indirect: common probe, DMA allocation, interrupt handling, PHY connection, and ethtool stats must work on both BCMA and platform hardware variants.
