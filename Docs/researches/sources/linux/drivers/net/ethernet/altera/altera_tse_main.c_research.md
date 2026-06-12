# Research: sources/linux/drivers/net/ethernet/altera/altera_tse_main.c

## Purpose

This is the core Altera Triple-Speed Ethernet MAC platform driver. It probes device-tree-described TSE instances, maps MAC/DMA/PCS resources, creates MDIO and phylink state, initializes rings and DMA, handles interrupts through NAPI, transmits and receives packets, manages MAC configuration, and binds either SGDMA or MSGDMA backend operations.

## Important APIs/Data Structures

- Module parameters `debug`, `dma_rx_num`, and `dma_tx_num` control message verbosity and ring sizes.
- `altera_tse_mdio_read()`, `altera_tse_mdio_write()`, `altera_tse_mdio_create()`, and `altera_tse_mdio_destroy()` expose the MAC embedded MDIO window as an `mii_bus`.
- RX/TX helpers allocate, DMA-map, unmap, and free `struct tse_buffer` ring entries.
- `tse_poll()`, `altera_isr()`, `tse_rx()`, and `tse_tx_complete()` implement interrupt-driven NAPI completion.
- `tse_start_xmit()` maps the linear SKB head and submits it through `priv->dmaops->tx_buffer`.
- `reset_mac()`, `init_mac()`, `tse_set_mac()`, multicast filter functions, and phylink callbacks manage MAC registers.
- `altera_tse_probe()` and `altera_tse_remove()` are the platform driver lifecycle entry points.
- `altera_dtype_sgdma` and `altera_dtype_msgdma` populate the `altera_dmaops` abstraction.

## Control Flow

Probe allocates an Ethernet netdev, selects the DMA backend from OF match data, maps SGDMA or MSGDMA resources, configures the DMA mask, maps the MAC and DMA CSR windows, builds a PCS regmap, reads IRQs and FIFO depths, obtains the MAC address, creates MDIO if PHY data is present, installs netdev/ethtool operations, registers NAPI, creates a Lynx PCS, creates phylink, and registers the netdev.

Open initializes DMA, resets/configures the MAC, allocates RX/TX rings, requests RX and TX IRQs, enables DMA interrupts, posts all RX descriptors, connects and starts phylink, enables NAPI and the netdev queue, starts RX DMA, then enables MAC RX/TX. IRQ handling clears DMA IRQs, disables them, and schedules NAPI. NAPI reclaims TX completions, receives up to budget packets, then reenables interrupts when complete. Shutdown reverses link, queue, NAPI, IRQ, MAC, DMA, and buffer state.

## Dependencies

The file depends on platform device, device tree, MDIO, phylink, Lynx PCS, regmap, netdev, NAPI, IRQ, DMA mapping, SKB, and MMIO APIs. It also depends on `altera_utils.h`, `altera_tse.h`, and external SGDMA/MSGDMA headers for backend functions referenced in the DMA operation tables.

## Integration Points

The platform driver matches `altr,tse-msgdma-1.0`, `altr,tse-1.0`, and `ALTR,tse-1.0`. Device tree must provide named memory resources such as `control_port`, DMA CSR/descriptor windows, optional `pcs`, `rx_irq`, `tx_irq`, FIFO depth properties, optional multicast/unicast capability booleans, optional `max-frame-size`, and PHY information. The networking stack enters through `net_device_ops`; phylink enters through `alt_tse_phylink_ops`; ethtool support is installed from `altera_tse_ethtool.c`.

## Risks

TX explicitly assumes no scatter/gather support and maps only `skb_headlen(skb)`, so feature flags must prevent fragmented SKBs from reaching the path. The multicast hash path is disabled by forcing `priv->hash_filter = 0`, indicating a known unresolved receive issue. `free_skbufs()` frees `tx_ring` but not `rx_ring`, which is notable for leak review. Error unwind in `tse_open()` has closely coupled IRQ and ring cleanup paths; a failed phylink connect jumps to the TX IRQ error label but only frees the RX IRQ on that path. Register reset can fail when PHY clocks are gated and is logged as debug rather than fatal.

## Test/Build Signals

Build signals include successful compilation against netdev, phylink, PCS, MDIO, and DMA backend APIs. Runtime signals include successful probe/register on both SGDMA and MSGDMA compatible strings, clean open/stop cycles, RX/TX traffic with NAPI completions, ethtool stats access, MTU rejection while running, phylink link-up speed/duplex changes, and error-path testing for missing DT resources or IRQ request failures.
