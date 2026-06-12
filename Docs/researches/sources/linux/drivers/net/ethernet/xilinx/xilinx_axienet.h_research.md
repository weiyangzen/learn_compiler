# Research: sources/linux/drivers/net/ethernet/xilinx/xilinx_axienet.h

## Purpose
This header defines the hardware constants, descriptor formats, statistics layout, private driver state, and low-level register helpers for the Xilinx AXI Ethernet driver.

## Important APIs/Data Structures
- Frame and option constants: `XAE_*_FRAME_SIZE`, `XAE_OPTION_*`, and `XAE_OPTION_DEFAULTS`.
- AXI DMA register, descriptor, interrupt, delay, and status masks.
- AXI Ethernet MAC register offsets and masks for reset, address filters, VLAN, interrupts, RX/TX config, flow control, speed, PHY status, MDIO, multicast, and statistics.
- Statistics enum: `enum temac_stat`.
- DMA structures: `struct axidma_bd` and `struct skbuf_dma_descriptor`.
- Main private state: `struct axienet_local`.
- Helper APIs: `axienet_ior()`, `axienet_iow()`, `axienet_dma_out32()`, `axienet_dma_out_addr()`, `axienet_lock_mii()`, `axienet_unlock_mii()`, `axienet_mdio_setup()`, and `axienet_mdio_teardown()`.

## Control Flow
This header does not execute driver flow, but it defines how AXI Ethernet source files manage MAC registers, DMA rings, phylink/PCS, MDIO locking, NAPI, DIM, hardware stats, DMA error work, and optional DMAengine-backed skb rings.

## Dependencies
- Linux DIM, netdevice, spinlock, interrupt, VLAN, phylink, skbuff, scatterlist/DMAengine-related types through included kernel headers.
- Optional 64-bit I/O support for `axienet_dma_out_addr()`.

## Integration Points
- Included by AXI Ethernet main and MDIO implementation files built as `xilinx_emac.o`.
- `struct axienet_local` is the shared state contract between MAC setup, DMA setup, NAPI, ethtool/statistics, phylink, MDIO, and error recovery.
- MDIO lock helpers coordinate register access with `mii_bus->mdio_lock` when a bus exists.

## Risks
- The header contains duplicate definitions of `XAXIDMA_BD_CTRL_TXSOF_MASK`, `XAXIDMA_BD_CTRL_TXEOF_MASK`, and `XAXIDMA_BD_CTRL_ALL_MASK`; identical values avoid semantic conflict but duplication is a maintenance risk.
- Hardware stats enum order must match hardware register order exactly.
- 64-bit DMA addressing depends on architecture support and the `XAE_FEATURE_DMA_64BIT` feature bit.
- The private state is broad and highly coupled, so field changes affect many driver subsystems.

## Test/Build Signals
- Build requires `CONFIG_XILINX_AXI_EMAC`, phylink, DIMLIB, Xilinx DMA support, and matching AXI Ethernet source files.
- Runtime validation should cover phylink link modes, MDIO setup, DMA ring operation, interrupt coalescing/DIM, hardware statistics, VLAN/multicast filters, and 32-bit versus 64-bit DMA descriptor programming.
